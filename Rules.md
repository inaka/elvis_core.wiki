# Rules

In this document we present all the rules supported by `elvis`, along with the available configuration options for each one. At the end of this document we share an [example `elvis.config` file](#example-elvisconfig) you can copy-paste (in your project's root) and then tweak to your liking.

Rules, and other important changes, like new options (starting from version 0.4.0) are identified with `(since ...)` for convenience purposes.

## Style

- [Line Length](#line-length)
- [No Tabs](#no-tabs)
- [No Trailing Whitespace](#no-trailing-whitespace)
- [Macro Names](#macro-names)
- [Macro Module Names](#macro-module-names)
- [Operator Spaces](#operator-spaces)
- [Nesting Level](#nesting-level)
- [God Modules](#god-modules)
- [No If Expression](#no-if-expression)
- [No Nested try...catch Blocks](#no-nested-trycatch-blocks)
- [Invalid Dynamic Calls](#invalid-dynamic-calls)
- [Used Ignored Variable](#used-ignored-variable)
- [No Behavior Info](#no-behavior-info)
- [Module Naming Convention](#module-naming-convention)
- [Function Naming Convention](#function-naming-convention)
- [Variable Naming Convention](#variable-naming-convention)
- [State Record and Type](#state-record-and-type)
- [No Spec With Records](#no-spec-with-records)
- [DRY: Don't Repeat Youself](#dry)
- [Max Module Line Length](#max-module-length)
- [Max Function Line Length](#max-function-length)
- [No call](#no-call)
- [No debug call](#no-debug-call)
- [No Common Caveats](#no-common-caveats)

## Project

- [No deps master erlang.mk](#no-deps-master-erlangmk)
- [No deps master rebar](#no-deps-master-rebar)
- [Protocol for deps erlang.mk](#protocol-for-deps-erlangmk)
- [Protocol for deps rebar](#protocol-for-deps-rebar)
- [Old configuration format](#old-configuration-format)

## How to disable rules

- [Disabling rules](#disabling-rules)

## The -elvis attribute

Per-module rules can also be configured using attribute `-elvis(_).`, with the same content as is expected in `elvis.config`'s `rules` option, e.g.:
```erlang
-elvis([{elvis_style, no_behavior_info, #{}}]).
-elvis([{elvis_style, no_nested_try_catch}]).
```

**Note**: a single attribute with a list of rules is _the same_ as multiples attributes with a list of rules each - the rules are "merged" - as in:
```erlang
-elvis([{elvis_style, no_behavior_info, #{}}, {elvis_style, no_nested_try_catch}]).
```

The `ignore` attribute, in this case, has limited value, since it'll be ignored for "other" modules. You can always play with the following, but results may not be surprising.
```erlang
-module(mymodule).
-elvis([{elvis_style, nesting_level, #{level => 4, ignore => [mymodule]}}]).
...
```

## Style

### Line Length

No line should be longer than `Limit`. Comments can be skipped.

**Options**

- `Limit :: pos_integer().`
  - Default `100`
- `SkipComments :: boolean().`
  - Default `false`

**Example**

```erlang
{elvis_style, line_length, #{limit => 100, skip_comments => false}}
```

### No Tabs

There should be no lines that contain tabs instead of spaces.

**Options**

- None.

**Example**

```erlang
{elvis_style, no_tabs}
%% or
{elvis_style, no_tabs, #{}}
```

### No Trailing Whitespace

There should be no lines that end with whitespace characters.

**Options**

- `IgnoreEmptyLines :: boolean().`
  - Default `false`

**Example**

```erlang
{elvis_style, no_trailing_whitespace, #{ignore_empty_lines => true}}
%% or
{elvis_style, no_trailing_whitespace, #{ignore_empty_lines => false}}
%% or (equivalently to 'false')
{elvis_style, no_trailing_whitespace}
```

### Macro Names

Macro names should only contain upper-case alphanumeric characters.

**Options**

- None.

**Example**

```erlang
{elvis_style, macro_names}
%% or
{elvis_style, macro_names, #{}}
```

### Macro Module Names

Macros should not be used in dynamic calls, either in the module position (i.e. `?SOME_MACRO:function_name()`) or the function position (i.e. `module_name:?FUNCTION()`). An exception to this is the usage of the `?MODULE` macro in the module position.

**Options**

- None.

**Example**

```erlang
{elvis_style, macro_module_names}
%% or
{elvis_style, macro_module_names, #{}}
```

### Operator Spaces

There should be a space in the position (e.g. `right` or `left`) of the operators specified. The operator can be any string.

**Options**

- `Rules :: [{right | left, string()}].`
  - Default `[{right, ","}, {right, "++"}, {left, "++"}]`

**Example**

```erlang
{elvis_style, operator_spaces, #{rules => [{right, ","}, {right, "++"}, {left, "++"}]}}
```

### Nesting Level

There shouldn't be any nested expressions that exceeds the specified level. Modules can be ignored.

**Options**

- `Level :: pos_integer().`
  - Default `4` (prior to [0.7.0](https://github.com/inaka/elvis_core/releases/tag/0.7.0) was `3`)
- `IgnoreModules :: [module()].`
  - Default `[]`

**Example**

```erlang
{elvis_style, nesting_level, #{level => 4, ignore => []}}
```

### God Modules

There shouldn't be any modules that export a number of functions greater than the specified limit. Modules can be ignored.

**Options**

- `Limit :: non_neg_integer().`
  - Default `25`
- `IgnoreModules :: [module()].`
  - Default `[]`

**Example**

```erlang
{elvis_style, god_modules, #{limit => 25, ignore => [some_module]}}
```

### No If Expression

`if` expressions shouldn't be used.

**Options**

- None.

**Example**

```erlang
{elvis_style, no_if_expression}
%% or
{elvis_style, no_if_expression, #{}}
```

### No Nested try...catch Blocks

`try...catch` expressions shouldn't be nested. In case there is a piece of code that can raise different exceptions, there should be only one `try...catch` block with guards for the different exceptions, or those exceptions should be handled somewhere else.

**Options**

- `IgnoreModules :: [module()].`
  - Default `[]`

**Example**

```erlang
{elvis_style, no_nested_try_catch}
%% or
{elvis_style, no_nested_try_catch, #{ignore => []}}
```

### Invalid Dynamic Calls

Avoid dynamic calls (i.e. `Module:f()`, `m:Function()` or `Module:Function()`) in modules where no `callback` attribute is defined.

**Options**

- `IgnoreModules :: [module()].`
  - Default `[]`

**Example**

```erlang
{elvis_style, invalid_dynamic_call, #{ignore => [some_module]}}
```

### Used Ignored Variable

Don't use a variable whose name indicates it is actually an ignored variable (i.e. it starts with an underscore `_Var`).

**Options**

- `IgnoreModules :: [module()].`
  - Default `[]`

**Example**

```erlang
{elvis_style, used_ignored_variable}
%% or
{elvis_style, used_ignored_variable, #{ignore => []}}
```

### No Behavior Info

Don't use attributes `behavior_info` or `behaviour_info`; use `callback` instead.

**Options**

- None.

**Example**

```erlang
{elvis_style, no_behavior_info}
%% or
{elvis_style, no_behavior_info, #{}}
```

### Module Naming Convention

All modules should be named according to the regular expression provided. Modules in the list of ignored modules will not be analyzed.

**Options**

- `Regex :: string()`.
  - Default `"^([a-z][a-z0-9]*_?)*(_SUITE)?$"`.
- `IgnoreModules :: [module()]`.
  - Default `[]`.

**Example**

```erlang
{elvis_style, module_naming_convention, #{regex => "^([a-z][a-z0-9]*_?)*(_SUITE)?$", ignore => []}}
```

### Function Naming Convention

All functions should be named according to the regular expression provided. Some modules can be ignored.

**Options**

- `Regex :: string()`.
  - Default `"^([a-z][a-z0-9]*_?)*(_SUITE)?$"`.
- `IgnoreModules :: [module()]`.
  - Default `[]`.
- `IgnoreModulesAndModuleFunctions :: [module() | {module(), function()}]`. (since [0.6.0](https://github.com/inaka/elvis_core/releases/tag/0.6.0))
  - Default `[]`.

**Example**

```erlang
{elvis_style, function_naming_convention, #{regex => "^([a-z][a-z0-9]*_?)*$", ignore => []}}
```

### Variable Naming Convention

All variables should be named according to the regular expression provided. Some modules can be ignored.

**Options**

- `Regex :: string()`.
  - Default `"^_?([A-Z][0-9a-zA-Z]*)$"`.
- `IgnoreModules :: [module()]`.
  - Default `[]`.

**Example**

```erlang
{elvis_style, variable_naming_convention, #{regex => "^_?([A-Z][0-9a-zA-Z]*)$", ignore => []}}
```

### State Record and Type

Every module that implements an OTP behavior in the following list should have a `state` record (`#state{}`) and a `state` type (`type()`):

- `gen_server`
- `gen_event` (since [0.7.0](https://github.com/inaka/elvis_core/releases/tag/0.7.0))
- `gen_fsm`
- `supervisor_bridge`

**Options**

- None.

**Example**

```erlang
{elvis_style, state_record_and_type}
%% or
{elvis_style, state_record_and_type, #{}}
```

### No Spec With Records

Don't use records in `-spec(_).`s; use types that map to records instead.

```erlang
%% Don't do
-spec some_function(#rec{}) -> ok.

%% Do
-type rec() :: #rec{}.
-spec some_function(rec()) -> ok.
```

**Options**

- None.

**Example**

```erlang
{elvis_style, no_spec_with_records}
%% or
{elvis_style, no_spec_with_records, #{}}
```

### DRY

The *Don't Repeat Yourself* ([DRY](http://en.wikipedia.org/wiki/Don't_repeat_yourself)) rule checks if there is repeated code within a module. A piece of code is considered repeated or duplicated when its structure can be found in at least another piece of code in the same module.

The `min_complexity` option determines the level of complexity a structure should have in order to be considered as repeated. For example, a simple list concatenation of two variables (i.e. `X ++ Y`) is a fairly simple expression that could be used any number of times within a module, but it wouldn't be correct to report it as repeated code. Only more complex expressions like an entire `case` structure would qualify as repeated code when all its clauses have the exact same code.

It's possible to tune the `min_complexity` parameter to what you consider correct by performing a trial and error process of setting a value and checking what `elvis` reports and repeat.

Some modules can be ignored.

**Options**

- `MinComplexity :: non_neg_integer()`.
  - Default `10`.
- `IgnoreModules :: [module()]`.
  - Default `[]`.

**Example**

```erlang
{elvis_style, dont_repeat_yourself}
%% or
{elvis_style, dont_repeat_yourself, #{min_complexity => 10, ignore => []}}
```

### Max Module Length

This specifies an upper bound on module file **line** length. It is possible to add exceptions, for specific modules, by adding them to the `ignore` list. Lines that are comments and/or whitespace can be either included or excluded from the line count.

**Notice**: this rule is not enforced by default. Check the [example `elvis.config` file](#example-elvisconfig) below to see how you can enforce it.

**Options**

- `MaxLength :: non_neg_integer()`.
  - Default `500`.
- `Ignore :: [module()]`.
  - Default `[]`.
- `CountComments :: boolean()`
  - Default `false`
- `CountWhitespace :: boolean()`
  - Default `false`

**Example**

```erlang
{elvis_style, max_module_length}
%% or
{elvis_style, max_module_length, #{max_length => 500, ignore => [], count_comments => false, count_whitespace => false}}.
```

### Max Function Length

This specifies an upper bound on function **line** length. Lines that are comments and/or whitespace can be either included or excluded from the line count.

**Options**

- `MaxLength :: non_neg_integer()`.
  - Default `30`.
- `CountComments :: boolean()`
  - Default `false`
- `CountWhitespace :: boolean()`
  - Default `false`
- `IgnoreFunctions :: [{module(), function(), arity()}]`
  - Default `[]`

**Example**

```erlang
{elvis_style, max_function_length}
%% or
{elvis_style, max_function_length, #{max_length => 30,
                                     count_comments => false,
                                     count_whitespace => false,
                                     ignore_functions => []}}.
```

### No call
(since [0.4.0](https://github.com/inaka/elvis_core/releases/tag/0.4.0))

This and the following two rules - [No debug call](#no-debug-call) and [No Common Caveats](#no-common-caveats) - raise warnings when certain functions are called.  This rule is used internally to implement the others and on its own makes no checks on your code (the default `no_call_functions` list is empty).  However, it is a convenient place to add your own list of calls to avoid (especially calls to third party libraries, where you can't just deprecate undesired functions).

**Notice**: this rule is not enforced by default. Check the [example `elvis.config` file](#example-elvisconfig) below to see how you can enforce it.

**Options**

- `IgnoreModules :: [module()]`.
  - Default `[]`.
- `NoCallFunctions :: [{module(), function(), arity()} | {module(), function()}]`.
   - Default `[]`.

**Examples**

```erlang
{elvis_style, no_call, #{ignore => [], no_call_functions => []}}.
```

### No debug call

Don't leave debugging function calls such as `io:format` or `ct:pal` in your source code.

**Options**

- `IgnoreModules :: [module()]`.
  - Default `[]`.
- `DebugFunctions :: [{module(), function(), arity()} | {module(), function()}]`.
   - Default `[{ct, pal}, {ct, print}, {io, format, 1}, {io, format, 2}]`.

**Examples**

```erlang
{elvis_style, no_debug_call}
%% or
{elvis_style, no_debug_call, #{ignore => [],
                               debug_functions => [{ct, pal}, {ct, print}, {io, format, 1}, {io, format, 2}]}}.
```

### No Common Caveats
(since [0.4.0](https://github.com/inaka/elvis_core/releases/tag/0.4.0))

The [Erlang Efficiency Guide](http://erlang.org/doc/efficiency_guide/commoncaveats.html) has a list of "Common Caveats" suggesting more efficient alternatives to several common functions.  This rule provides warnings if you call "inefficient" functions that have entirely equivalent (efficient) alternatives.

**Options**

- `IgnoreModules :: [module()]`.
  - Default `[]`.
- `CaveatFunctions :: [{module(), function(), arity()} | {module(), function()}]`.
   - Default `[{timer, send_after,2},
               {timer, send_after,3},
               {timer, send_interval,2},
               {timer, send_interval,3},
               {erlang, size, 1}
              ]`.

**Notice**: this rule is not enforced by default. Check the [example `elvis.config` file](#example-elvisconfig) below to see how you can enforce it.

**Examples**

```erlang
{elvis_style, no_common_caveats_call}
%% or
{elvis_style, no_common_caveats_call, #{ignore => [],
                                        caveat_functions => [{timer, send_after,2},
                                                             {timer, send_after,3},
                                                             {timer, send_interval,2},
                                                             {timer, send_interval,3},
                                                             {erlang, size, 1}]}}.
```

### No deps master erlang.mk

Don't use branch `master` as the origin of your dependency; use specific tags - or commits - instead.

**Options**

- `IgnoreModules :: [module()]`.
  - Default `[]`.

**Example**

```erlang
{elvis_project, no_deps_master_erlang_mk, #{ignore => []}}
```

### No deps master rebar

Don't use branch `master` as the origin of your dependency; use specific tags - or commits - instead.

**Options**

- `IgnoreModules :: [module()]`.
  - Default `[]`.

**Example**

```erlang
{elvis_project, no_deps_master_rebar, #{ignore => []}}
```

### Protocol for deps erlang.mk

Use a specific protocol for `deps`.

**Options**

- `Regex :: string()`.
  - Default `(https://.*|[0-9]+([.][0-9]+)*)`.
- `IgnoreModules :: [module()].`
  - Default `[]`

**Example**

```erlang
{elvis_project, protocol_for_deps_erlang_mk, #{regex => "(https://.*|[0-9]+([.][0-9]+)*)", ignore => []}}
```

### Protocol for deps rebar

Use a specific protocol for `deps`.

**Options**

- `Regex :: string()`.
  - Default `(https://.*|[0-9]+([.][0-9]+)*)`.
- `IgnoreModules :: [module()].`
  - Default `[]`

**Example**

```erlang
{elvis_project, protocol_for_deps_rebar, #{regex => "(https://.*|[0-9]+([.][0-9]+)*)", ignore => []}}
```

### Old configuration format

Checks the `elvis.config` doesn't have an old file format.

**Options**

- None.

**Example**

```erlang
{elvis_project, old_configuration_format}
```

## Disabling rules

Rules (as used by you, in `elvis.config`) come in 3-element tuples (if you use options) or 2-element tuples (if you don't). To disable a rule you need to use the 3-element form and the reserved word `disable`: let's consider you want to disable rule `elvis_style:no_tabs`; you do `{elvis_style, no_tabs, disable}` and you're done!

### The "ignore" option

Module-level rules implement a generic ignore mechanism that allows skipping analysis in elements of your choice.
It suffices to add the `ignore` list to your rules, as per the example below.
```erlang
-elvis([{elvis_style, invalid_dynamic_call, #{ ignore => [elvis_core]}}]).
-elvis([{elvis_style, no_debug_call, #{ ignore => [elvis_result, elvis_utils]}}]).
```

You can add the exceptions using the following syntax:
* whole module: `ignore => [mod]`
* same name functions: `ignore => [{mod, fun}]` (available for **`elvis_style`-based rules only**)
* module, function and arity: `ignore => [{mod, fun, arity}]` (available for **`elvis_style`-based rules only**)

## Example `elvis.config`

```erlang
[{elvis, [
    {config, [
        #{ dirs => ["src/**", "test/**"],
           filter => "*.erl",
           ruleset => erl_files,
           rules => [
               % these are not enforced by default, so are added here for completeness
                {elvis_style, max_module_length, #{}},
                {elvis_style, no_common_caveats_call, #{}}
               % your exceptional rules
           ] },
        #{ dirs => ["."],
           filter => "Makefile",
           ruleset => makefiles,
           rules => [
               % your exceptional rules
           ] },
        #{ dirs => ["."],
           filter => "rebar.config",
           ruleset => rebar_config,
           rules => [
               % your exceptional rules
           ] },
        #{ dirs => ["."],
           filter => "elvis.config",
           ruleset => elvis_config,
           rules => [
               % your exceptional rules
           ] }
    ]},
    {verbose, true}
]}].
```