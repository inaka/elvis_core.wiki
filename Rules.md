# Rules

In this document, we present all the rules supported by `elvis` and the available configuration options for each one. At the end of this document, we share an [example `elvis.config` file](#example-elvisconfig) you can copy-paste (in your project's root) and then tweak to your liking.

Rules and other significant changes, like new options (starting from version `0.4.0`), are identified with `(since ...)` for convenience purposes.

## Style

- [Line Length](#line-length)
- [No Tabs](#no-tabs)
- [No Trailing Whitespace](#no-trailing-whitespace)
- [Macro Names](#macro-names)
- [Macro Module Names](#macro-module-names)
- [No Macros](#no-macros)
- [No Block Expressions](#no-block-expressions)
- [Operator Spaces](#operator-spaces)
- [No Space](#no-space)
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
- [DRY: Don't Repeat Yourself](#dry)
- [Max Module Line Length](#max-module-length)
- [Max Function Line Length](#max-function-length)
- [No call](#no-call)
- [No debug call](#no-debug-call)
- [No Common Caveats](#no-common-caveats)
- [Atom Naming Convention](#atom-naming-convention)
- [No throw](#no-throw)
- [No `$ `](#no--)
- [No author](#no-author)
- [No catch expressions](#no-catch-expressions)
- [Numeric Format](#numeric-format)
- [Behaviour Spelling](#behaviour-spelling)
- [Always Shortcircuit](#always-shortcircuit)

## Project

- [No deps master erlang.mk](#no-deps-master-erlangmk)
- [No deps master rebar](#no-deps-master-rebar)
- [No deps with branches](#no-deps-with-branches)
- [Protocol for deps erlang.mk](#protocol-for-deps-erlangmk)
- [Protocol for deps](#protocol-for-deps)
- [Old configuration format](#old-configuration-format)

## How to disable rules

- [Disabling rules](#disabling-rules)

## The -elvis attribute

Per-module rules can also be configured using attribute `-elvis(_).`, with the same content as is expected in `elvis.config`'s `rules` option, e.g.:
```erlang
-elvis([{elvis_style, no_behavior_info, #{}}]).
-elvis([{elvis_style, no_nested_try_catch}]).
```

**Note**: a single attribute with a list of rules is _the same_ as multiple attributes with a list of rules each - the rules are "merged" - as in:
```erlang
-elvis([{elvis_style, no_behavior_info, #{}}, {elvis_style, no_nested_try_catch}]).
```

In this case, the `ignore` attribute has limited value since it'll be ignored for "other" modules. You can always play with the following, but results may not be surprising.
```erlang
-module(mymodule).
-elvis([{elvis_style, nesting_level, #{ level => 4, ignore => [mymodule] }}]).
...
```

## BEAM files

Specific rules (signaled with "Works on `.beam` file? Yes!") allow you to perform analysis directly on beam files (instead of source code). 

Though this analysis may be useful for pin-pointing certain elements, beware that, e.g., reported line numbers will most surely not correspond with those in the source file.

## Style

### Line Length

No line should be longer than `Limit`. Comments can be skipped.

**Options**

- `Limit :: pos_integer().`
  - Default `100`
- `SkipComments :: false | any | whole_line.`
  - Default `false`, means _emit a warning for every line that goes over `Limit`_
  - `any` means _don't emit a warning if the part of the line that goes over `Limit` belongs to a comment_
  - `whole_line` means _don't emit a warning if the line that goes over `Limit` is *just* a comment_

**Example**

```erlang
{elvis_text_style, line_length, #{ limit => 100
                                 , skip_comments => false
                                 }}
```

### No Tabs

There should be no lines that contain tabs instead of spaces.

**Options**

- None.

**Example**

```erlang
{elvis_text_style, no_tabs}
%% or
{elvis_text_style, no_tabs, #{}}
```

### No Trailing Whitespace

There should be no lines that end with whitespace characters.

**Options**

- `IgnoreEmptyLines :: boolean().`
  - Default `false`

**Example**

```erlang
{elvis_text_style, no_trailing_whitespace, #{ ignore_empty_lines => true }}
%% or
{elvis_text_style, no_trailing_whitespace, #{ ignore_empty_lines => false }}
%% or (equivalently to 'false')
{elvis_text_style, no_trailing_whitespace}
```

### Macro Names

Macro names should only contain upper-case alphanumeric characters.

> Works on `.beam` file? Not really! (it consumes results Ok, but these might be unexpected)

**Options**

- `Regex :: string()`. (since [1.0.0](https://github.com/inaka/elvis_core/releases/tag/1.0.0))
  - Default `"^([A-Z][A-Z_0-9]+)$"`.

**Example**

```erlang
{elvis_style, macro_names}
%% or
{elvis_style, macro_names, #{ regex => "^([A-Z][A-Z_0-9]+)$" }}
```

### Macro Module Names

Macros should not be used in dynamic calls, either in the module position (i.e. `?SOME_MACRO:function_name()`) or the function position (i.e. `module_name:?FUNCTION()`). An exception to this is the usage of the `?MODULE` macro in the module position.

> Works on `.beam` file? Not really! (it consumes results Ok, but these might be unexpected)

**Options**

- None.

**Example**

```erlang
{elvis_style, macro_module_names}
%% or
{elvis_style, macro_module_names, #{}}
```

### No Macros
(since [1.3.2](https://github.com/inaka/elvis_core/releases/tag/1.3.2))

Macros should be avoided. An exception to this is the usage of predefined macros, like `FUNCTION`, and `MODULE`. User-defined exceptions can also be found in option `allow`.

> Works on `.beam` file? Not really! (it consumes results Ok, but these might be unexpected)

**Options**

- `Allow :: [atom()]` 
  - Default `disable`.

**Example**

```erlang
{elvis_style, no_macros}
%% or
{elvis_style, no_macros, #{ allow => ['SERVER'] }}
```

### No Block Expressions
(since [1.4.0](https://github.com/inaka/elvis_core/releases/tag/1.4.0))

Block expressions should be avoided.

> Works on `.beam` file? Yes.

**Example**

```erlang
{elvis_style, no_block_expressions}
%% or
{elvis_style, no_block_expressions, #{}}
```

### Operator Spaces

There should be a space in the position (e.g., `right` or `left`) of the operators specified. The operator can be any string.

> Works on `.beam` file? Not really! (it consumes results Ok, but these might be unexpected)

**Options**

- `Rules :: [{right | left, string()}].`
  - Default
    - Before [2.0.0](https://github.com/inaka/elvis_cor/_Before_/2.0.0): `[{right, ","}, {right, "++"}, {left, "++"}]`
   _Before_ [2.0.0](https://github.com/inaka/elvis_core/releases/tag/2.0.0):
```erlang
          [{right, "++"}, {left, "++"}, {right, "="}, {left, "="}, {right, "+"}, {left, "+"},
           {right, "-"}, {left, "-"}, {right, "*"}, {left, "*"}, {right, "/"}, {left, "/"},
           {right, "=<"}, {left, "=<"}, {right, "<"}, {left, "<"}, {right, ">"}, {left, ">"},
           {right, ">="}, {left, ">="}, {right, "=="}, {left, "=="}, {right, "=:="}, {left, "=:="},
           {right, "/="}, {left, "/="}, {right, "=/="}, {left, "=/="}, {right, "--"}, {left, "--"},
           {right, "=>"}, {left, "=>"}, {right, ":="}, {left, ":="}, {right, "<-"}, {left, "<-"},
           {right, "<="}, {left, "<="}, {right, "||"}, {left, "||"}, {right, "|"}, {left, "|"},
           {right, "::"}, {left, "::"}, {right, "->"}, {left, "->"}, {right, ","}]
```

**Example**

```erlang
{elvis_style, operator_spaces, #{ rules => [{right, ","}
                                          , {right, "++"}
                                          , {left, "++"}
                                           ]
                                }}
```

### No Space
(since [1.4.0](https://github.com/inaka/elvis_core/releases/tag/1.4.0))

There should be no space in the position (e.g., `right` or `left`) of the text specified. The text can be any string.

> Works on `.beam` file? Not really! (it consumes results Ok, but these might be unexpected)

**Options**

- `Rules :: [{right | left, string()}].`
  - Default `[{right, "("}, {left, ")"}, {left, ","}]`

**Example**

```erlang
{elvis_style, no_space, #{ rules => [{right, "("}
                                   , {left, ")"}
                                   , {left, ","}
                                    ]
                                }}
```

### Nesting Level

There shouldn't be any nested expressions that exceed the specified level.

> Works on `.beam` file? Yes!

**Options**

- `Level :: pos_integer().`
  - Default `4` (prior to [0.7.0](https://github.com/inaka/elvis_core/releases/tag/0.7.0) was `3`)

**Example**

```erlang
{elvis_style, nesting_level, #{ level => 4 }}
```

### God Modules

There shouldn't be any modules that export a number of functions greater than the specified limit.

> Works on `.beam` file? Yes!

**Options**

- `Limit :: non_neg_integer().`
  - Default `25`

**Example**

```erlang
{elvis_style, god_modules, #{ limit => 25 }}
```

### No If Expression

`if` expressions shouldn't be used.

> Works on `.beam` file? Yes!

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

> Works on `.beam` file? Yes!

**Example**

```erlang
{elvis_style, no_nested_try_catch}
%% or
{elvis_style, no_nested_try_catch, #{}}
```

### Invalid Dynamic Calls

Avoid dynamic calls (i.e. `Module:f()`, `m:Function()` or `Module:Function()`) in modules where no `callback` attribute is defined.

> Works on `.beam` file? Yes!

**Example**

```erlang
{elvis_style, invalid_dynamic_call, #{}}
```

### Used Ignored Variable

Don't use a variable whose name indicates it is actually an ignored variable (i.e., it starts with an underscore `_Var`).

> Works on `.beam` file? Yes!

**Example**

```erlang
{elvis_style, used_ignored_variable}
%% or
{elvis_style, used_ignored_variable, #{}}
```

### No Behavior Info

Don't use attributes `behavior_info` or `behaviour_info`; use `callback` instead.

> Works on `.beam` file? No.

**Options**

- None.

**Example**

```erlang
{elvis_style, no_behavior_info}
%% or
{elvis_style, no_behavior_info, #{}}
```

### Module Naming Convention

All modules should be named according to the regular expression provided.

> Works on `.beam` file? Yes!

**Options**

- `Regex :: string()`.
  - Default `"^([a-z][a-z0-9]*_?)*(_SUITE)?$"`.

**Example**

```erlang
{elvis_style, module_naming_convention, #{ regex => "^([a-z][a-z0-9]*_?)*(_SUITE)?$" }}
```

### Function Naming Convention

All functions should be named according to the regular expression provided.

> Works on `.beam` file? Yes!

**Options**

- `Regex :: string()`.
  - Default `"^([a-z][a-z0-9]*_?)*(_SUITE)?$"`.

**Example**

```erlang
{elvis_style, function_naming_convention, #{ regex => "^([a-z][a-z0-9]*_?)*$" }}
```

### Variable Naming Convention

All variables should be named according to the regular expression provided.

> Works on `.beam` file? Yes!

**Options**

- `Regex :: string()`.
  - Default `"^_?([A-Z][0-9a-zA-Z]*)$"`.

**Example**

```erlang
{elvis_style, variable_naming_convention, #{ regex => "^_?([A-Z][0-9a-zA-Z]*)$" }}
```

### State Record and Type

Every module that implements an OTP behavior in the following list should have a `state` record (`#state{}`) and a `state` type (`type()`):

- `gen_server`
- `gen_event` (since [0.7.0](https://github.com/inaka/elvis_core/releases/tag/0.7.0))
- `gen_fsm`
- `supervisor_bridge`

> Works on `.beam` file? Yes!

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

> Works on `.beam` file? Yes!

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

The `min_complexity` option determines the level of complexity a structure should have to be considered as repeated. For example, a simple list concatenation of two variables (i.e., `X ++ Y`) is a fairly simple expression that could be used any number of times within a module. Still, it wouldn't be correct to report it as repeated code. Only more complex expressions like an entire `case` structure would qualify as repeated code when all its clauses have the exact same code.

It's possible to tune the `min_complexity` parameter to what you consider correct by performing a trial and error process of setting a value, checking what `elvis` reports, and repeating.

> Works on `.beam` file? Yes!

**Options**

- `MinComplexity :: non_neg_integer()`.
  - Default `10`.

**Example**

```erlang
{elvis_style, dont_repeat_yourself}
%% or
{elvis_style, dont_repeat_yourself, #{ min_complexity => 10 }}
```

### Max Module Length

This specifies an upper bound on module file **line** length. Lines that are comments and/or whitespace can be either included or excluded from the line count.

**Notice**: this rule is not enforced by default. Check the [example `elvis.config` file](#example-elvisconfig) below to see how you can enforce it.

> Works on `.beam` file? Not really! (it consumes results Ok, but these might be unexpected, since the files are pre-processed)

**Options**

- `MaxLength :: non_neg_integer()`.
  - Default `500`.
- `CountComments :: boolean()`
  - Default `false`
- `CountWhitespace :: boolean()`
  - Default `false`

**Example**

```erlang
{elvis_style, max_module_length}
%% or
{elvis_style, max_module_length, #{ max_length => 500
                                  , count_comments => false
                                  , count_whitespace => false
                                  }}
```

### Max Function Length

This specifies an upper bound on function **line** length. Lines that are comments and/or whitespace can be either included or excluded from the line count.

> Works on `.beam` file? Not really! (it consumes results Ok, but these might be unexpected, since the files are pre-processed)

**Options**

- `MaxLength :: non_neg_integer()`.
  - Default `30`.
- `CountComments :: boolean()`
  - Default `false`
- `CountWhitespace :: boolean()`
  - Default `false`

**Example**

```erlang
{elvis_style, max_function_length}
%% or
{elvis_style, max_function_length, #{ max_length => 30
                                    , count_comments => false
                                    , count_whitespace => false
                                    }}
```

### No call
(since [0.4.0](https://github.com/inaka/elvis_core/releases/tag/0.4.0))

This and the following two rules - [No debug call](#no-debug-call) and [No Common Caveats](#no-common-caveats) - raise warnings when certain functions are called.  This rule is used internally to implement the others and, on its own, makes no checks on your code (the default `no_call_functions` list is empty).  However, it is a convenient place to add your own list of calls to avoid (especially calls to third party libraries, where you can't just deprecate undesired functions).

**Notice**: this rule is not enforced by default. Check the [example `elvis.config` file](#example-elvisconfig) below to see how you can enforce it.

> Works on `.beam` file? Yes!

**Options**

- `NoCallFunctions :: [{module(), function(), arity()} | {module(), function()}]`.
   - Default `[]`.

**Examples**

```erlang
{elvis_style, no_call, #{ no_call_functions => [] }}
```

### No debug call

Don't leave debugging function calls such as `io:format` or `ct:pal` in your source code.

> Works on `.beam` file? Yes!

**Options**

- `DebugFunctions :: [{module(), function(), arity()} | {module(), function()}]`.
   - Default: `[{ct, pal}, {ct, print}, {io, format, 1}, {io, format, 2}, {erlang, display, 1}]` (`{erlang, display, 1}` is onl _Before_ [2.0.0](https://github.com/inaka/elvis_core/releases/tag/2.0.0)).

**Examples**

```erlang
{elvis_style, no_debug_call}
%% or
{elvis_style, no_debug_call, #{ debug_functions => [{ct, pal}
                                                  , {ct, print}
                                                  , {io, format, 1}
                                                  , {io, format, 2}
                                                   ]
                              }}
```

### No Common Caveats
(since [0.4.0](https://github.com/inaka/elvis_core/releases/tag/0.4.0))

The [Erlang Efficiency Guide](http://erlang.org/doc/efficiency_guide/commoncaveats.html) has a list of "Common Caveats" suggesting more efficient alternatives to several common functions.  This rule provides warnings if you call "inefficient" functions with entirely equivalent (efficient) alternatives.

> Works on `.beam` file? Yes!

**Options**

- `CaveatFunctions :: [{module(), function(), arity()} | {module(), function()}]`.
   - Default `[{timer, send_after, 2}
             , {timer, send_after, 3}
             , {timer, send_interval, 2}
             , {timer, send_interval, 3}
             , {erlang, size, 1}
              ]`.

**Notice**: this rule is not enforced by default. Check the [example `elvis.config` file](#example-elvisconfig) below to see how you can enforce it.

**Examples**

```erlang
{elvis_style, no_common_caveats_call}
%% or
{elvis_style, no_common_caveats_call, #{ caveat_functions => [{timer, send_after, 2}
                                                            , {timer, send_after, 3}
                                                            , {timer, send_interval, 2}
                                                            , {timer, send_interval, 3}
                                                            , {erlang, size, 1}
                                                             ]
                                       }}
```

### Atom Naming Convention
(since [1.0.0](https://github.com/inaka/elvis_core/releases/tag/1.0.0))

All atoms should be named according to the regular expression provided. Atoms enclosed in apostrophes have special meaning and are thus handled by a different configuration option (use `same` if you want the same value as `regex`).

> Works on `.beam` file? Yes!

**Options**

- `Regex :: string()`.
  - Default `"^([a-z][a-z0-9]*_?)*(_SUITE)?$"`.
- `EnclosedAtoms :: string()`.
  - Default `".*"`.

**Examples**

```erlang
{elvis_style, atom_naming_convention, #{ regex => "^([a-z][a-z0-9]*_?)*(_SUITE)?$"
                                       , enclosed_atoms => ".*"
                                       }}
```

### No throw
(since [1.4.0](https://github.com/inaka/elvis_core/releases/tag/1.4.0))

Raising exceptions with `throw` is discouraged. This rule warns you about unintended use of that function.

> Works on `.beam` file? Yes!

**Options**

- None.

**Examples**

```erlang
{elvis_style, no_throw, #{}}
```

### No `$ 
_Before_.0.0](https://github.com/inaka/elvis_core/releases/tag/2.0.0))

Do not use `$ `, use `$\s` instead.

> Works on `.beam` file? No

**Options**

- None.

**Examples**

```erlang
{elvis_style, no_dollar_space, #{}}
```

### No autho
_Before_.0.0](https://github.com/inaka/elvis_core/releases/tag/2.0.0))

[Paraphrasing @aboroska…](https://github.com/inaka/elvis_core/issues/149#issuecomment-699679362):
The custom of adding an `author` attribute came from Ericsson with the intention to help operations/testers to call/notify the right developers when a crash happened.
It's not used anymore.

> Works on `.beam` file? Yes!

**Options**

- None.

**Examples**

```erlang
{elvis_style, no_author, #{}}
```

### No catch expressions
(since [1.4.0](https://github.com/inaka/elvis_core/releases/tag/1.4.0))

Use of catch expressions is discouraged, for performance reasons (always generates a stacktrace) and consumption reasons (hindered readability, as per [Catch and Throw](https://www.erlang.org/doc/reference_manual/expressions.html#catch))

> Works on `.beam` file? Yes!

**Options**

- None.

**Examples**

```erlang
{elvis_style, no_catch_expressions, #{}}
```

### Numeric Format
(since [1.3.0](https://github.com/inaka/elvis_core/releases/tag/1.3.0))

All numbers should be formatted according to the regular expression(s) provided. There is a general regex, and also one for integers and one for floats.
By default, all numbers are valid. The goal of the rule is to allow devs to warn on the presence of numbers like `1_23_456_7890` and require them to be written either as `1_234_567_890` or `1234567890`, instead.

> Works on `.beam` file? No. (numbers there are just numbers; they can't be formatted)

**Options**

- `Regex :: string()`.
  - Default `".*"`.
- `IntRegex :: string() | same`.
  - Default `same`.
  - `same` means _use the generic regex_
- `FloatRegex :: string() | same`.
  - Default `same`.
  - `same` means _use the generic regex_

**Examples**

```erlang
{elvis_style, numeric_format, #{ regex => "^[^_]*$"  % Don't use underscores
                               , int_regex => ".*"   % Except for integers
                               , float_regex => same
                               }}
```

### Behaviour Spelling

Use a consistent spelling for behaviour attributes in modules.

> Works on `.beam` file? Yes.

**Options**

- `Spelling :: behaviour | behavior`.
  - Default `behaviour`.

**Examples**

```erlang
{elvis_style, behaviour_spelling, #{ spelling => behaviour }}
```

### Always Shortcircui
_Before_.0.0](https://github.com/inaka/elvis_core/releases/tag/2.0.0))

Use short-circuiting operators instead of the regular ones.

> Works on `.beam` file? Yes.

**Options**

- None.

**Examples**

```erlang
{elvis_style, always_shortcircuit, #{}}
```

### No deps master erlang.mk

(Only available _before_ [2.0.0](https://github.com/inaka/elvis_core/releases/tag/2.0.0))

Don't use branch `master` as the origin of your dependency; use specific tags - or commits - instead.

**Example**

```erlang
{elvis_project, no_deps_master_erlang_mk, #{}}
```

### No deps master rebar

(Only available _before_ [2.0.0](https://github.com/inaka/elvis_core/releases/tag/2.0.0))

Don't use branch `master` as the origin of your dependency; use specific tags - or commits - instead.

**Example**

```erlang
{elvis_project, no_deps_master_rebar, #{}}
```

### No deps with branches

(Only available _since_ [2.0.0](https://github.com/inaka/elvis_core/releases/tag/2.0.0))

Don't use branches (i.e. `{branch, "my-branch"}`) for deps in `rebar.config` files.
Prefer `tag` or `ref` instead.

**Example**

```erlang
{elvis_project, no_branch_deps, #{}}
```

### Protocol for deps erlang.mk

(Only available _before_ [2.0.0](https://github.com/inaka/elvis_core/releases/tag/2.0.0))

Use a specific protocol for `deps`.

**Options**

- `Regex :: string()`.
  - Default `(https://.*|[0-9]+([.][0-9]+)*)`.

**Example**

```erlang
{elvis_project, protocol_for_deps_erlang_mk, #{ regex => "(https://.*|[0-9]+([.][0-9]+)*)" }}
```

### Protocol for deps

Use a specific protocol for `deps`.
This rule was called `protocol_for_deps_rebar` _before_ [2.0.0](https://github.com/inaka/elvis_core/releases/tag/2.0.0).

**Options**

- `Regex :: string()`.
  - Default `(https://.*|[0-9]+([.][0-9]+)*)`.

**Example**

* _before_ [2.0.0](https://github.com/inaka/elvis_core/releases/tag/2.0.0)
```erlang
{elvis_project, protocol_for_deps_rebar, #{ regex => "(https://.*|[0-9]+([.][0-9]+)*)" }}
```
* _since_ [2.0.0](https://github.com/inaka/elvis_core/releases/tag/2.0.0)
```erlang
{elvis_project, protocol_for_deps, #{ regex => "(https://.*|[0-9]+([.][0-9]+)*)" }}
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

Rules (as used by you, in `elvis.config`) come in 3-element tuples (if you use options) or 2-element tuples (if you don't). To disable a rule, you need to use the 3-element form, and the reserved word `disable`: let's consider you want to disable rule `elvis_text_style:no_tabs`; you do `{elvis_text_style, no_tabs, disable}`, and you're done!

### The "ignore" option

Module-level rules implement a generic ignore mechanism that allows skipping analysis in elements of your choice.
It suffices to add the `ignore` list to your rules, as per the example below.
```erlang
-elvis([{elvis_style, invalid_dynamic_call, #{ ignore => [elvis_core]}}]).
-elvis([{elvis_style, no_debug_call, #{ ignore => [elvis_result, elvis_utils]}}]).
```

You can add the exceptions using the following syntax:
* whole module: `ignore => [mod]`
* functions (by name only): `ignore => [{mod, fun}]` (available for **`elvis_style`-based rules only**)
* module, function and arity: `ignore => [{mod, fun, arity}]` (available for **`elvis_style`-based rules only**)

## Example `elvis.config`

```erlang
[{elvis, [
    {config, [
        #{ dirs => ["src/**", "test/**"]
         , filter => "*.erl"
         , ruleset => erl_files
         % these are not enforced by default, so are added here for completeness
         , rules => [{elvis_style, max_module_length, #{}}
                   , {elvis_style, no_common_caveats_call, #{}}
                    ]
         }
      , #{ dirs => ["."]
         , filter => "rebar.config"
         , ruleset => rebar_config
         , rules => [] }
      , #{ dirs => ["."]
         , filter => "elvis.config"
         , ruleset => elvis_config
         , rules => [] }
    ]}
  , {verbose, true}
]}].
```

# Rulesets

Rulesets in `elvis` are used to group individual rules together and can save a lot of duplication. `elvis` currently has four pre-defined rulesets, but gives you the ability to specify custom rulesets in the configuration file.

The five pre-defined rulesets are:

* `hrl_files`, for Erlang header files.
* `erl_files`, for Erlang source files.
* `makefiles`, for Makefiles. (_Before_ [2.0.0](https://github.com/inaka/elvis_core/releases/tag/2.0.0))
* `rebar_config`, for rebar configuration files.
* `elvis_config`, for elvis configuration files.

Custom rulesets are defined in a `{<ruleset>, #{}}` tuple in `elvis`' configuration. Each key in the map represents the ruleset name and is mapped to a list of rules as otherwise defined in a standard ruleset.

Example configuration with a custom ruleset (named `my_ruleset`):

```erlang
[{elvis, [
    {rulesets,
        #{ my_ruleset => [{elvis_style, max_module_length, #{}}
                        , {elvis_style, no_common_caveats_call, #{}}
                         ]
         }
    }
  , {config,
        [#{ dirs => ["src/**" , "test/**"]
          , filter => "*.erl"
          , ruleset => my_ruleset
          }
        ]
    }
]}].
```