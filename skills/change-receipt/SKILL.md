---
name: change-receipt
description: Produce a plain-language receipt for a code change (a commit, a branch, a PR or uncommitted work) that a person who cannot read code can use to approve it. Use when asked to review, explain or sign off a change, or for a "receipt" or "recibo".
---

# Change receipt

The reader cannot read code. They approve a change by reading a short receipt shaped like a diff.
Every line marked as validated must be backed by a test that fails when that behaviour is broken.
Anything not backed that way goes under another heading. Never the other way round.

## Steps

1. **Find the change.** Ask which change if it is not obvious. Get the code before and after
   (`git diff A..B`, `git show <commit>`, or the working tree against HEAD). Keep both versions
   so tests can run against each.

2. **Ask for intent, if the person is there.** In one short question: "What was this change meant
   to do?" Their answer is the yardstick. If they are not available, write it from the commit
   message and say in the receipt that the intent was inferred.

3. **Write behaviour sentences.** One sentence per thing that changed, in before/after form, about
   what a user or the business sees, never about functions or files. Also write sentences for
   what must stay the same (nothing broke).

4. **One test per sentence.** Use the project's own test setup if it has one. Otherwise write the
   smallest harness that runs the real code (stub the network, the browser, the clock). Never
   copy the logic into the test. Name each test with its sentence.

5. **Run every test against before AND after.**
   - A "changed" sentence must fail on before and pass on after. If it passes on both, the test
     does not prove the sentence: move it to UNVERIFIED and say why in plain words.
   - A "stays the same" sentence must pass on both.
   - A sentence that fails on after is a BUG.

6. **Break the code on purpose (mutation testing).** Run the tool for the language, limited to the
   changed lines:

   | language | tool |
   |---|---|
   | JavaScript, TypeScript | Stryker (`npx stryker run`) |
   | C# | Stryker.NET |
   | Scala | Stryker4s |
   | Java, Kotlin | PIT (pitest) |
   | Python | mutmut |
   | Go | gremlins |
   | Rust | cargo-mutants |
   | PHP | Infection |
   | Ruby | mutant (free for open source only) |
   | Swift | Muter |
   | C, C++ | Mull |
   | anything else | universalmutator (text-based, cruder) |

   If no tool can be installed, break each changed line by hand and say so in RELIABILITY: it is
   weaker, because the reviewer chose where to break.
   For each surviving break: either a sentence is missing (write it, or list the gap under
   UNVERIFIED), or the break changes nothing observable (say so in the technical notes).
   Bug tests (step 5) fail on after by design: keep them out of the mutation run, which needs a
   green suite.
   If this step adds or strengthens sentences, run step 5 again for them.
   Check the tool really ran: a score of 0% or 100% on the first try is suspicious until you have
   seen one break get caught and one get through.

7. **Blind second reviewer.** Give a fresh agent the tests with the sentences removed (label them
   "Test 1..N") and the after code. Ask it to (a) say in plain words what each test checks and
   (b) list behaviours of the change no test covers. Compare: a test it describes differently from
   its sentence goes to UNVERIFIED. Every gap it names gets checked by running the code; a confirmed
   wrong behaviour is a BUG, a choice that might be intended is a QUESTION.
   If you cannot launch another agent, prepare the blinded tests in a folder, say so in RELIABILITY,
   and tell the person they can run that review in a fresh session.

8. **Anything that cannot run here** (needs a Mac, a phone, a paid service, production data) goes
   under UNVERIFIED with the reason. Never guess it.

9. **Write the receipt**, then the technical notes below it, in one file
   (`receipt-<short-id>.md` unless told otherwise).

## The receipt

Write it in the person's language. Inside a code block, so it reads like a diff. Full sentences,
no jargon: no function, file or parameter names, no tool names. If a technical word is
unavoidable, explain it in the same sentence. Concise means short, not telegraphic.

**It must fit on about one screen (40 lines at most).** The person reads it to decide, not to
audit. So: merge related lines into one; only the most important things that stay the same (two or
three); at most five lines per section, most important first; one example per bug. Everything else
(the full list of sentences, each survivor, harness details) goes in the technical notes below,
and the receipt says one line about how many more there are there.

Sections, in this order, and leave out any that is empty:

- **VALIDATED**: `-` line for how it was before, `+` line for how it is now. A two-space indent for
  things that stay the same. Only behaviours whose test passed both checks of step 5.
- **BUGS**: `✗` lines. What a user (or the owner reading the numbers) would see go wrong, with a
  concrete example.
- **QUESTIONS**: `?` lines, impersonal ("X stops being counted. Is that intended?"). Behaviour
  changes the intent did not mention, and choices that could go either way.
- **WARNINGS**: `!` lines. Consequences outside the code: numbers no longer comparable, data that
  changes meaning, something to tell users.
- **UNVERIFIED**: `·` lines. What was not tested and why, including weak tests.
- **RELIABILITY OF THIS RECEIPT**: how many deliberate breaks were made and how many the tests
  caught; whether a tool chose them or the reviewer did; how far the blind reviewer agreed.

Example (Spanish reader):

```
VALIDADO  (si alguien lo rompe, una prueba se pone en rojo)

- Abrir la web en una pestaña de fondo contaba como visita,
  aunque nadie la mirara nunca.
+ Ahora solo cuenta cuando alguien la mira.

  Cambiar de pestaña y volver no cuenta otra visita. (Igual que antes.)


BUGS

✗ Si alguien llega desde Reddit y después descarga desde el enlace
  de tu newsletter, la descarga se apunta a Reddit, no a la newsletter.


DUDAS

? Se deja de contar las pestañas que nadie mira. ¿Es lo que se quería?


AVISOS

! Los números de antes y después del 4 de diciembre no se pueden
  comparar: ahora hay menos visitas falsas.


SIN COMPROBAR

· La parte de la app del Mac. Solo se puede probar en un Mac.


FIABILIDAD DE ESTE RECIBO

  Un programa estropeó el código 33 veces a propósito, sin que yo
  eligiera dónde. Las pruebas se dieron cuenta en 30.
  Otro revisor leyó las pruebas sin ver este recibo y coincidió en
  todo menos en un punto.
```

## Rules

- A "stays the same" line that was only true before because the feature did not exist yet
  ("nothing was counted, so test copies were not counted either") proves nothing: leave it out of
  the receipt.
- A `+` line without a test that failed before and passes after is not validated. Move it.
- Do not soften a bug into a question to be polite. If it is wrong for a user, it is a bug.
- Do not fix anything while writing the receipt. The receipt describes the change as it is.
- Do not edit the project's files. Keep tests and harnesses in a separate folder and tell the person
  where, so the receipt can be re-run.
- If you made a mistake in the harness (a tool that did not really run, a test that tested the
  wrong thing), say so in the technical notes, with what you fixed.
