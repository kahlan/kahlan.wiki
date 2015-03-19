# Planned

**1. Change the `Matcher::register($name, $class)` signature to `Matcher::register($name, $class, $for = null)`** 

It'll allow to register several matchers using the same matcher name. For example with: `Matcher::register('toContain', 'my\matcher\ToContainNode', 'my\class\DomClass')`, the `my\matcher\ToContainNode` matcher will be used instead of the default `kahlan\matcher\ToContain` if `$actual` is an instance of `my\class\DomClass`

**2. Adding a TAP reporter.**

**3. Adding a JSON reporter.**

# Not planned yet

**1. Port the [capybara](jnicklas/capybara) API to Kahlan (or a kahlan plugin)**

**2. Allows to built a complete code coverage from multiple incomplete runs**

Necessary for allowing parallelization or supporting acceptance testing.