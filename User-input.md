- Explain why WebEngine avoids direct use of `$_GET`, `$_POST`, and `$_FILES`.
- Explain the value of structured, typed access to input.

## Reading input

- The `Input` class is available from the Service Container, so just request it as a `go` or `do` parameter when you need it.
- Cover query string, body data, and file uploads at a high level.
- Explain how input is accessed from page logic.

## Handling actions

- Explain how submitted actions map to `do_*` methods.
- Explain how this supports explicit page behaviour.

## Validation and normalisation

- Explain where validation should happen.
- Encourage keeping validation close to page behaviour but reusable when it grows.

******

Other concepts adjacent to user input are [[cookies]] and [[sessions]].
