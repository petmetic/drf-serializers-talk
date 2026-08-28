---
marp: true
theme: default
paginate: true
class: lead
style: |
  section { font-family: Calibri, Arial, sans-serif; color: #1A2B24; font-size: 21px; padding: 34px 56px; }
  h1, h2 { font-family: Cambria, Georgia, serif; color: #0C4B33; }
  h1 { font-size: 40px; margin: 0 0 8px; }
  h2 { font-size: 27px; margin: 0 0 10px; }
  h3 { font-family: Calibri, Arial, sans-serif; font-size: 18px; font-weight: bold; letter-spacing: 2px; text-transform: uppercase; color: #2E8B67; margin: 0 0 6px; }
  section.dark h3 { color: #6FCBA0; }
  section.lead h1 { color: #FFFFFF; }
  section.dark { background: #0B2E22; color: #FFFFFF; }
  section.dark h1, section.dark h2 { color: #FFFFFF; }
  code { color: #0C4B33; }
  p { margin: 6px 0; }
  ul, ol { margin: 6px 0; padding-left: 1.3em; }
  li { margin: 3px 0; line-height: 1.28; }
  li > ul, li > ol { margin: 2px 0; }
  pre { font-size: 14.5px; line-height: 1.28; margin: 8px 0; padding: 10px 14px; }
  code { font-size: 0.92em; }
  table { font-size: 26px; width: 100%; border-collapse: collapse; }
  th, td { padding: 10px 14px; }
  blockquote { font-size: 18px; margin: 8px 0; padding: 4px 14px; }
  img { display: block; margin: 6px auto; max-width: 94%; }
  .cols { display: grid; grid-template-columns: 1fr 1fr; gap: 28px; align-items: start; }
  .cols pre { margin: 8px 0 0; font-size: 23px; }
  .cols ul { margin-top: 8px; }
  .cols p { font-size: 23px; line-height: 1.45; }
  .cols li { font-size: 23px; line-height: 1.45; margin: 12px 0; }
  .kicker { color: #2E8B67; letter-spacing: 2px; font-size: 0.68em; font-weight: bold; text-transform: uppercase; }
  .star { color: #E9A23B; font-weight: bold; }
  .green { color: #2E8B67; font-weight: bold; }
  .red { color: #C0392B; font-weight: bold; }
  .muted { color: #6B7C74; font-style: italic; }
---

<!-- _class: lead dark -->

### Django REST Framework

# Stop Overriding Everything

## serializers, validation, and knowing when to leave well enough alone


<!--
Framing: most DRF pain isn't 'how do serializers work' — it's 'which method do I
override, and when should I NOT?'. By the end you'll have a decision map for
exactly that. Audience is jr-to-senior; keep the mental model concrete (a Signup
serializer and an Album with nested Tracks) and spend the back half on nesting,
which is where seniors still get bitten. Star = override this. Set expectation:
~20 min, stop me for questions on the code slides.
-->

---

<span class="kicker">The goal</span>

## What you'll leave with

1. **A mental model** — One class, two directions: read = to_representation, write = validate + save + to_representation.
2. **A validation ladder** — field method → declarative validators → validate(attrs). Use the lowest rung that works.
3. **A nesting playbook** — prefetch for reads; override create()/update() for writes — nothing else does it for you.

<br>

<span class="star">★</span> = override this. *The whole talk is really one question: is this a job for a specific method, a validator, or nothing at all?*

<!--
Three promises. (1) The mental model kills half the confusion — people forget a
serializer runs in two totally different directions. (2) The validation ladder:
juniors jump straight to validate() or even override to_internal_value; usually
a field method or a built-in validator is enough. (3) Nesting is the senior
trap: reads silently N+1, writes silently do nothing until you override
create/update. Repeat the framing question — specific method, validator, or nothing —
it's the through-line.
-->

---

<span class="kicker">Mental model</span>

## One serializer, two directions

![h:425 center](diagrams/g1.png)

<!--
Draw the split explicitly, but don't oversell it as two fully independent
tracks — it's really a fork that rejoins. The single most common source of
confusion is treating a serializer as one thing; it's two pipelines sharing a
field list, PLUS the write pipeline hands off to the read pipeline at the very
end. Ask the room: 'when you override to_representation, does it run on a
POST?' (yes — any view that returns Response(serializer.data) after save()
calls it). That matters in practice: to_representation logic can't be scoped to
'read requests only' just by living in that method. Point at the stars:
to_internal_value/validate_<field>, validate, create/update, save,
to_representation (shared). Everything later is a zoom into the write leg
plus the nesting variants. Note the write row's full order, since it's easy
to get wrong: is_valid() → run_validation() → to_internal_value() (which
loops fields and calls each validate_<field>() as it goes) → run_validators()
(the serializer-level Meta.validators=[...] list) → validate(attrs), called
exactly once, last, only after every field has already passed.
-->

---

<span class="kicker">Write path</span>

## The write pipeline — where your specific methods live

![h:200 center](diagrams/g2.png)

<br>

`is_valid()` drives `run_validation()` → per-field loop → `run_validators()` → object-level `validate()` → `save()`. The five <span class="star">★</span> are the only spots you normally touch.

<!--
This is the spine of the whole talk — I'll keep coming back to it. Key beats:
per-field validation happens N times inside to_internal_value's loop;
object-level validate(attrs) runs ONCE after, and only if every field passed.
validated_data is the boundary — before it you have raw-ish attrs, after it
you're clear to save. Note the five stars: to_internal_value, validate_<field>,
validate, save→create/update, to_representation. Everything grey/blue is DRF's
plumbing you inherit for free. run_validators() (green, unstarred, bottom-left
of the second row) is the serializer-level declarative Meta.validators=[...]
rung, sitting between to_internal_value/validate_<field> and validate(attrs) —
not something you override, just something that runs.

What validate_<field>() runs after, internally: for each field DRF first calls
field.get_value(data) to pull the raw value out of the incoming dict, then
field.run_validation(value), which itself calls to_internal_value() (type
coercion) followed by run_validators() (the field's declarative validators=[]
list). Only if that succeeds does DRF call your validate_<field_name>(value)
method — so by the time your code runs, the value is already coerced and has
already passed its declarative validators. Whatever validate_<field_name>
returns becomes the final validated value for that field.
-->

---

<span class="kicker">Overview</span>

## The customizable methods — the cast

| | Method | What it's for |
|---|---|---|
| <span class="star">★</span> | `validate_<field>()` | one field, in isolation |
| <span class="star">★</span> | `validate(attrs)` | cross-field / object-level |
| <span class="star">★</span> | `to_internal_value()` | reshape incoming data |
| <span class="star">★</span> | `to_representation()` | reshape outgoing data |
| <span class="star">★</span> | `create()` / `update()` | persist — incl. nested |
| ✓ | `validators=[]` | reusable / uniqueness rule — **instead of** `validate_<field>()` or `validate(attrs)` |
| ✓ | `save(**kwargs)` | inject non-client data — **instead of** overriding `create()`/`update()` |

*Next: for each ★, exactly when to reach for it — and when to reach for something simpler.*

<!--
Quick tour, ~30s each — don't deep-dive here, that's the next slides. The five
stars are the real override surface. The last two rows are the point of the
whole talk: validators=[] replaces validate_<field>()/validate(attrs) for
reusable or uniqueness rules, and save(**kwargs) replaces overriding
create()/update() when all you need is to inject a value DRF didn't get from
the client (owner, timestamps). Tee it up: 'every checkmark row is code you
don't have to write or test.' Then move into the validation section.
-->

---

<!-- _class: lead dark -->

## Part 1 · The write path

# Validation

field method → declarative validators → validate(attrs). Start with the simplest option that works.

<!--
Say it explicitly: everything in this section lives on the WRITE path — data
coming IN, being deserialized and validated. We haven't touched output yet;
that's part 2. Section framing: validation has a ladder. Bottom rung =
per-field method (cheap, automatic). Middle = declarative validators
(reusable, DRF renders the error). Top = validate(attrs) for anything
cross-field. The mistake is starting at the top or, worse, hacking validation
into to_internal_value. Three slides: the field method, the cross-field trap,
and the declarative shortcut.
-->

---

<span class="kicker">When to override</span>

## validate_&lt;field&gt;() — one field, in isolation

<div class="cols">
<div>

```python
class SignupSerializer(serializers.ModelSerializer):
    username = serializers.CharField()

    # runs per field, AFTER type coercion
    def validate_username(self, value):
        value = value.strip().lower()
        if User.objects.filter(username=value).exists():
            raise serializers.ValidationError("Taken.")
        return value        # must return the value
```

</div>
<div>

- Normalise or check ONE field on its own.
- You get the coerced Python value, not raw input.
- DRF finds it by name — zero wiring.
- Must return the (possibly transformed) value.
- Only sees its own field. Need siblings? → validate().

</div>
</div>

<!--
The workhorse. Name convention validate_<fieldname>; DRF calls it automatically
inside the per-field loop. You receive the already-coerced value (so a
DateField gives you a date, not a string). Two rules people forget: you MUST
return the value (forgetting = the field silently becomes None), and it's
strictly single-field — self.initial_data is the only way to peek at siblings
and that's a smell we'll kill on the next slide. Good uses: normalising
(lowercase email), a uniqueness check with a custom message, a cheap business
rule.

ELI5: it's like a teacher checking one kid's spelling test, all by itself —
tidy up the messy handwriting first (that's the coercion), then look and see
if it's right. If two kids already used the same answer, say "taken." You
always have to hand the paper back, or it just vanishes.
-->

---

<span class="kicker">Validation · anti-pattern → fix</span>

## The cross-field trap

<div class="cols">
<div>

**PROBLEM**
```python
# ✗ validate_<field> can't see siblings
def validate_password(self, value):
    # reach into RAW input to find the other?
    if value != self.initial_data.get("password_confirm"):
        raise serializers.ValidationError("Mismatch")
    return value
```

**FIX**
```python
# ✓ cross-field logic lives in validate(attrs)
def validate(self, attrs):
    if attrs["password"] != attrs["password_confirm"]:
        raise serializers.ValidationError(
            {"password_confirm": "Passwords do not match"})
    return attrs
```

</div>
<div>

**Why:** initial_data is raw and unvalidated — you skip type coercion and every other field's checks, and ordering bugs creep in. validate(attrs) sees the clean, fully-validated dict.

</div>
</div>

<!--
This is THE validation anti-pattern I see most. The tell is self.initial_data
inside a validate_<field>. Problems: initial_data is pre-coercion raw input;
the sibling may itself be invalid; and field order isn't guaranteed. The fix
is free — validate(attrs) receives the coerced, all-fields-passed dict, and
you can attach the error to a specific field with a dict. Attaching to
password_confirm (not non_field_errors) makes the frontend highlight the right
box. Mention: validate() only runs if every field-level check passed, so attrs
is trustworthy.

ELI5: comparing two kids' answers is easier once both papers are graded and
neat. Peeking at someone's messy rough draft (initial_data) to compare against
is asking for trouble — wait for the clean, final versions of both (attrs),
then compare.
-->

---

<span class="kicker">Validation · reach for this first</span>

## Prefer declarative validators

<div class="cols">
<div>

```python
class Meta:
    model = Booking
    validators = [
        UniqueTogetherValidator(
            queryset=Booking.objects.all(),
            fields=["room", "date"],
            message="Room already booked."),
    ]

email = serializers.EmailField(validators=[
    UniqueValidator(queryset=User.objects.all())])
```

</div>
<div>

- Rule is reusable, declarative, or a uniqueness constraint.
- UniqueValidator = one field; UniqueTogether = a combo.
- DRF renders the 400 and the message for you.
- Less code to test than a hand-written validate().
- Reach here **before** writing validate(attrs).

</div>
</div>

<!--
The rung people skip. If the rule is 'this field/combo must be unique' or any
reusable constraint, DRF already ships it. UniqueTogetherValidator needs the
fields present in the input, so watch out with read_only or defaulted fields
(common gotcha — mention if time). The payoff: declarative validators are
data, not code paths; they compose, they're reusable across serializers, and
DRF formats the error. Only drop to validate(attrs) when the logic is
genuinely custom and cross-field.

ELI5: instead of writing your own note that says "check nobody else picked
this name," you just put a sticker on the box that says "one per customer" —
and the store (DRF) enforces it for you. No note to write, no note to forget.
-->

---

<span class="kicker">Validation/save · anti-pattern → fix</span>

## Don't override create() just to set a value

<div class="cols">
<div>

**OVERKILL**
```python
# ✗ overriding create() to stamp the user
def create(self, validated_data):
    validated_data["owner"] = self.context["request"].user
    return super().create(validated_data)
```

**FIX**
```python
# ✓ pass it at save() — no override
serializer.save(owner=request.user)

# ✓ or declare it once, reusably
owner = serializers.HiddenField(
    default=serializers.CurrentUserDefault())
```

</div>
<div>

**Rule:** save(**kwargs) merges straight into validated_data. Override create()/update() only when the PERSISTENCE differs (nested writes, side effects) — never just to inject a value.

</div>
</div>

<!--
Bridge slide between validation and nesting. Overriding create() to set owner
is the most common needless override — it couples your serializer to
request.context and you now own a method you have to keep in sync. Two clean
options: pass it at the call site with serializer.save(owner=request.user), or
declare it once with HiddenField + CurrentUserDefault so it's automatic and
testable. Land the rule hard: override create/update for BEHAVIOUR (how it
saves), not for VALUES (what gets saved). That rule is exactly what makes the
nesting section legitimate — there, the persistence genuinely differs.

ELI5: if you just need to write your name on a letter before it's mailed, you
don't build a whole new mail truck — you just write your name on it right
before it goes (save(owner=...)). Building a new truck (overriding create())
is a lot of extra work for one little name.
-->

---

<!-- _class: lead dark -->

## Part 2 · The read path

# Output

<!--
Reset the room's attention. We're switching direction: everything in part 1
was data coming IN. Now it's data going OUT — the read path, serializing an
instance back to JSON. One slide here: to_representation vs
SerializerMethodField, and the None gotcha. Short section, then part 3 is
where it gets meatier.
-->

---

<span class="kicker">When to override to_representation()</span>

## Shaping output: reach for the smallest tool

<div class="cols">
<div>

```python
# one computed field? don't override to_representation
full_name = serializers.SerializerMethodField()
def get_full_name(self, obj):
    return f"{obj.first} {obj.last}"

# override only to reshape the WHOLE object:
def to_representation(self, instance):
    data = super().to_representation(instance)
    data["price"] = f"${data['price']}"
    return data
```

</div>
<div>

- Add a field → SerializerMethodField (read-only, cheap).
- Reshape the whole dict / rename keys → to_representation().
- Always call super() first, then mutate.

**Gotcha:** if the attribute is None, DRF emits null and SKIPS field.to_representation — your custom output never runs on None.

</div>
</div>

<!--
Talking points — say both halves, don't just jump to to_representation:

"This is the only method in the read section we'd want to override, and we
only override it if we need to reshape the whole dict, rename keys, or drop a
field based on some other field being present — business logic that only
matters for the representation layer.

But before you override it — if all you need is ONE extra computed field,
don't override to_representation for that. Use a SerializerMethodField
instead: declare the field, write a get_<name> method, done. It's read-only,
it's cheap, and DRF wires it up for you — zero reason to touch
to_representation just to bolt on one derived value.

Only reach for overriding to_representation when you're reshaping the WHOLE
object — renaming keys, formatting several fields together, conditionally
dropping something. And when you do: always call super() first so you start
from DRF's already-built dict, then mutate that.

One gotcha worth a beat: if the attribute is None, DRF emits null and SKIPS
calling the field's to_representation entirely. So if you're doing custom
formatting in there, it silently never runs on None — handle that case
earlier (get_attribute) or upstream, not inside to_representation."

ELI5: if a finished drawing just needs one more sticker, you stick the
sticker on — you don't repaint the whole picture. Only repaint the whole
thing (to_representation) when you're changing more than one spot at once.
-->

---

<!-- _class: lead dark -->

## Part 3

# Nesting

Silent N+1 on reads, silent no-ops on nested writes, and a shared-child leak that hides from single-object tests.

<!--
New section, new mode of failure. Everything so far was one flat object. Now:
what happens when a serializer contains another serializer. Three gotchas,
both directions — reads silently N+1, writes silently do nothing until you
override create/update, and a subtler one where many=True reuses a single
child instance across rows. These are the bugs that pass code review and blow
up in production, and they're where senior devs still get bitten.
-->

---

<span class="kicker">Nesting · read</span>

## Nested reads: the silent N+1

![h:550 center](diagrams/g5.png)

<!--
The bug that ships. A nested TrackSerializer(many=True) reads album.tracks per
album; without prefetch that's a query each, so a 100-row list is 101 queries.
It's invisible in the serializer code — the query is triggered lazily inside
to_representation when the ListSerializer iterates. Fixes: prefetch_related
for reverse/M2M, select_related for forward FK, both set on the view's
queryset (or get_queryset). Django Debug Toolbar / assertNumQueries in tests
catches it. Rule of thumb: every nested serializer field is a prefetch you owe.
-->

---

<span class="kicker">Nesting · write</span>

## Nested writes: DRF won't save it for you

<div class="cols" style="grid-template-columns: 0.8fr 1.2fr;">
<div>

- many=True validates the children just fine…
- …but ModelSerializer.create()/update() refuse to save nested relations.
- DRF raises on purpose — it can't guess your write semantics.

> "The .create() method does not support writable nested fields by default."

→ overriding create() and update() is **mandatory** here, not optional.

</div>
<div>

![h:530 center](diagrams/g4.png)

</div>
</div>

<!--
Contrast with the earlier 'don't override create() for a value' — here
overriding is REQUIRED, because the persistence genuinely differs. Validation
of nested data works out of the box (ListSerializer runs the child per item,
errors come back indexed per item). But the default create/update assert-fail
on writable nested because DRF refuses to guess: replace children? merge?
delete missing? That's your domain decision. Read the actual error aloud —
people recognise it. Next two slides: the create and update implementations.
-->

---

<span class="kicker">Nesting · write</span>

## Override create() for nested writes

<div class="cols">
<div>

```python
class AlbumSerializer(serializers.ModelSerializer):
    tracks = TrackSerializer(many=True)

    class Meta:
        model = Album
        fields = ["id", "title", "tracks"]

    def create(self, validated_data):
        tracks = validated_data.pop("tracks")
        album = Album.objects.create(**validated_data)
        Track.objects.bulk_create(
            [Track(album=album, **t) for t in tracks])
        return album
```

</div>
<div>

- pop the nested key first — the parent model can't accept it.
- Create the parent, then the children with the FK set.
- bulk_create keeps it to one INSERT for the children.
- Same shape for M2M-through or any side effect.

</div>
</div>

<!--
The canonical nested create. Three moves: pop the nested key (Album() would
choke on tracks=[...]); create the parent; bulk_create children pointing at
the parent. Wrap in transaction.atomic() in real code so a bad child rolls
back the album — mention it. This is also where side effects belong (fire an
event, write an audit row) because you're already owning persistence. Keep it
boring and explicit; clever nested-write libraries exist but hide exactly the
decisions you want visible.

ELI5: you're packing a lunchbox and some snacks. You can't put snacks in a
lunchbox that doesn't exist yet — so first you make the lunchbox, THEN drop
the snacks in and label each one with which lunchbox it belongs to.
-->

---

<span class="kicker">Nesting · write</span>

## update() is the hard one — decide your sync

<div class="cols">
<div>

```python
def update(self, instance, validated_data):
    tracks = validated_data.pop("tracks", None)
    instance.title = validated_data.get("title", instance.title)
    instance.save()
    if tracks is not None:            # PATCH may omit it
        instance.tracks.all().delete()   # simplest: replace
        Track.objects.bulk_create(
            [Track(album=instance, **t) for t in tracks])
    return instance
```

</div>
<div>

- Replace (delete + recreate): simplest, but churns PKs & breaks FKs to tracks.
- Production: match on id → create new / update existing / delete missing.
- Respect PATCH: only touch keys that are present.
- This is a domain call — DRF stays out of it deliberately.

</div>
</div>

<!--
Talking points — this slide got skipped in the last run-through, don't let
that happen again, it's the hardest one:

"We just saw create() — pop the nested data, create the parent, bulk-create
the children. update() looks like it should be the same idea, but it's
genuinely harder, and this is where I've seen even senior devs get bitten.

Same shape at first — pop tracks out of validated_data, update the parent's
own fields, save it. Then, if tracks were actually sent, delete all the
existing ones and bulk-create the new list from scratch.

That's the simplest thing that works, and it's fine for a demo or an internal
tool. But in production it has real costs: every track gets a brand new
primary key on every save. If anything else points at a track by id — a
favorites table, an audit log, a bookmarked URL — that reference silently
breaks. And you're doing a full delete-and-reinsert even if only one track's
title changed.

The production version diffs by id instead: incoming items with an id that
still exist get updated in place; items with no id are new, so you create
them; existing children not in the incoming payload get deleted. Three
branches instead of one delete-all-then-recreate.

One line worth pointing at: `if tracks is not None`. On a PATCH request the
client might not send tracks at all — they're just updating the title. Without
that guard you'd wipe out all the children just because they weren't in this
particular request. That's what protects partial updates.

And notice: DRF doesn't help you here at all. Not a bug, not a gap —
deliberate. What syncing a list of children actually means for your app is a
business decision, not a serialization decision, so DRF punts it entirely to
you."

ELI5: your friend hands you an updated list of their favorite toy cars.
Simplest way: throw out ALL their old cars and buy the whole list fresh — but
now car #7's old "this is MY car" sticker points at a car that's gone. Better
way: keep the cars still on the list, fix the ones that changed, toss what's
missing, buy only what's new. More steps, but nothing gets broken by mistake.
-->

---

<span class="kicker">Nesting · both directions</span>

## The shared-child gotcha

<div class="cols">
<div>

**PROBLEM**
```python
# many=True builds ONE child, reused for every row
class TrackSerializer(serializers.ModelSerializer):
    def to_representation(self, instance):
        self._row = instance     # ✗ leaks into next row
        ...
```

**FIX**
```python
# ✓ pass instance through locals — never stash on self
class TrackSerializer(serializers.ModelSerializer):
    def to_representation(self, instance):
        data = super().to_representation(instance)
        mins, secs = divmod(instance.duration_seconds, 60)
        data["duration_display"] = f"{mins}:{secs:02d}"
        return data
```

</div>
<div>

- many=True wraps ONE child instance in a ListSerializer.
- That child is reused for every item in the list.
- Stash state on self and row 2 sees row 1's data.
- Keep child methods pure — use locals, not attributes.

**Rare, but brutal to debug:** the bug only appears with more than one item, so single-object tests pass.

</div>
</div>

<!--
Talking points — you weren't sure this one was even in the deck last time,
it is, and it's short:

"One more gotcha, and it's a genuinely sneaky one. When you write
TrackSerializer(many=True), it feels like DRF spins up a separate serializer
instance per track. It doesn't. many=True wraps a SINGLE child instance
inside a ListSerializer, and that one instance gets reused for every item in
the list, one after another.

That matters the moment you stash anything on self inside a child method —
here, self._row = instance. Row one runs, sets self._row, does its thing.
Row two runs on the SAME instance, overwrites self._row — and if row one's
logic hadn't finished reading it yet, or you're relying on it later, you're
now looking at row one's data while processing row two.

The reason this one is brutal in practice: it only shows up once your list
has more than one item. Test it with a single object — which is what most
people reach for first — and it passes clean. It's only in production, with
a real multi-row list, that it breaks. Rule of thumb: nested serializer
methods need to be pure — pass data through locals and return values, never
park state on self."

ELI5: imagine one teacher grading every kid's test with the SAME sticky note
to write down whose test it is. If they forget to peel it off between
students, kid #2's test might still say kid #1's name on it. Give each grading
pass its own scratch paper (a local variable), not one shared sticky note
(self).

Good place to pause for questions before the recap.
-->

---

<span class="kicker">The payoff</span>

## The override decision map

![h:530 center](diagrams/g3.png)

<!--
The takeaway slide — the one they'll photograph. Walk top to bottom by goal:
single field → validate_<field>; cross-field → validate; reusable/unique →
declarative validators (green, not an override); non-client data → save
kwargs / CurrentUserDefault (green); parse differently → to_internal_value;
reshape output → to_representation or SerializerMethodField; persist
nested/side effects → create/update. The discipline: pick the goal first, then
the lowest-cost tool. Every green box is code you didn't write. Pause here.
-->

---

<!-- _class: lead dark -->

# Recap

<span class="star">★</span> **Two directions, one class**

<br>

<span class="star">★</span> **Climb the validation ladder**
field method → validators=[] → validate(attrs). Start with the simplest option that works.

<br>

<span class="star">★</span> **Override for behaviour, not values**
save(**kwargs) / HiddenField before create(). Override when persistence differs.

<br>

<span class="star">★</span> **Nesting is opt-in work**
prefetch_related for reads; hand-written create()/update() for writes.

<br>
<br>

**Docs:** [Serializers](https://www.django-rest-framework.org/api-guide/serializers/) · [Validators](https://www.django-rest-framework.org/api-guide/validators/) · [Relations](https://www.django-rest-framework.org/api-guide/relations/) · [Fields](https://www.django-rest-framework.org/api-guide/fields/)

<!--
Land the four reflexes: (1) name the direction, (2) climb the ladder don't
leap to the top, (3) override for behaviour not values, (4) nesting is manual
on both sides — prefetch for reads, create/update for writes. Point at docs:
serializers and validators pages are the two to actually read. Open for
questions — likely ones: writable nested libraries (drf-writable-nested — fine,
but understand what it hides), performance of validate() queries, and
read_only/write_only interplay. Time check: this should land right at ~20
minutes with a couple of pauses.
-->
