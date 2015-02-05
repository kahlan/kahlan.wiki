# Planned for 1.1.0

* Adding a Layer patcher, see https://github.com/crysalead/kahlan/issues/5
* Change the `Matcher::register($name, $class)` signature to `Matcher::register($name, $class, $for = null)` 

> It'll allow to register several matchers using the same matcher name. For example with: `Matcher::register('toContain', 'my\matcher\ToContainNode', 'my\class\DomClass')`, the `my\matcher\ToContainNode` matcher will be used instead of the default `kahlan\matcher\ToContain` matcher if `$actual` is an instance of `my\class\DomClass`


# Not planned

* Port [capybara](jnicklas/capybara) API to Kahlan (or a kahlan plugin)