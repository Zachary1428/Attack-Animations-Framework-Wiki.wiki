# Commands

AAF command root:
- `/AAF`

## Framework commands

- `/AAF reload`
  - reload framework config and animation profiles
- `/AAF profiles`
  - list loaded animation tuning profiles
- `/AAF config`
  - print framework config summary

## Pipeline commands

- `/AAF pipeline`
  - pipeline help
- `/AAF pipeline reload`
  - reload pipeline config/profiles and re-apply hard overrides
- `/AAF pipeline profiles`
  - list loaded pipeline profiles
- `/AAF pipeline config`
  - print pipeline config summary

## Suggested operator workflow

1. Edit config/profile files.
2. Run `/AAF reload`.
3. Run `/AAF pipeline reload`.
4. Validate with `/AAF config` and `/AAF pipeline config`.