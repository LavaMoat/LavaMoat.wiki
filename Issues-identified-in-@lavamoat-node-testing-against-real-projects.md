## manual test against an example webpack build

- [ ] LM sometimes produces policy containing `"a": true, "a.b": true`
- [ ] Endo ignores one type of peer dependency definition (https://github.com/endojs/endo/issues/3123) - but we could maybe fix it on our side with a hook?
- [ ] Can't handle `../` navigating above the entrypoint/root
- [ ] Policy generation: inspecting modules gets to the end but never finishes (not diagnosed why yet)