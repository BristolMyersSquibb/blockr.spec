# The components of blockr.ui: the first set, the icons, `bound` and their tests
Status: settled on 2026-11-24. Design for [UI kit and design system for the client](Rewrite-1.7).

One of the designs for blockr.ui as the client's UI kit ([UI kit and design system for the client](Rewrite-1.7)): the components that blockr.ui offers every package, after React Aria's Tailwind starter kit, of which the first set moves from core's React SDK on `js-state`.
It covers the icons that blockr.ui offers from Lucide's set, the interface `Bound`, through which an input takes the value that it shows and submits, and how the components are tested, in blockr.ui and in the packages that draw with them.
It shapes the issues of [UI kit and design system for the client](Rewrite-1.7#work) that offer the icons, [blockr.ui#113](https://github.com/BristolMyersSquibb/blockr.ui/issues/113), move the components to blockr.ui, [blockr.ui#114](https://github.com/BristolMyersSquibb/blockr.ui/issues/114), and import them in the dock, the assistant and the DAG, [blockr.dock#673](https://github.com/BristolMyersSquibb/blockr.dock/issues/673), [blockr.assistant#319](https://github.com/BristolMyersSquibb/blockr.assistant/issues/319) and [blockr.graph#12](https://github.com/BristolMyersSquibb/blockr.graph/issues/12).
The issues that declare the list of theme variables, switch core, split its React SDK, draw the icons of core, the dock and the assistant, and write the design system's article rely on it too: [blockr.ui#110](https://github.com/BristolMyersSquibb/blockr.ui/issues/110), [blockr.core#866](https://github.com/BristolMyersSquibb/blockr.core/issues/866), [blockr.core#869](https://github.com/BristolMyersSquibb/blockr.core/issues/869), [blockr.core#871](https://github.com/BristolMyersSquibb/blockr.core/issues/871), [blockr.dock#674](https://github.com/BristolMyersSquibb/blockr.dock/issues/674), [blockr.assistant#320](https://github.com/BristolMyersSquibb/blockr.assistant/issues/320) and [blockr.ui#116](https://github.com/BristolMyersSquibb/blockr.ui/issues/116).
How a package builds against the components and how they load belong to [Building on blockr.ui](Rewrite-1.7.4), and the jobs that they draw with belong to [The theme variables](Rewrite-1.7.2).
The binding's rules, core's `useValue()` and where overlays open belong to [UI modules in JS](Rewrite-1.1.7).
The block icon and the status dot, which read core's statuses and categories, belong to [Drawing the board](Rewrite-1.1.8#the-block-icon-and-the-status-dot).

## What must hold

1. Every component of core's React SDK on `js-state` moves to blockr.ui with its name and its props, so that a UI that draws with one changes only its import, from `@blockr/core/react` to `@blockr/ui`.
   The one exception is `Stack`, which becomes `FormLayout` ([The first set](#the-first-set)).
2. A component needs nothing of another blockr package: an input takes its value through `Bound`, an interface of blockr.ui's, and knows no host, no block and no board option ([UI kit and design system for the client](Rewrite-1.7#what-must-hold)).
3. An input that takes a `bound` keeps the contract's rules for the value through it: it shows the value that the `bound` gives, except while the user types, and it submits only as the user acts ([UI modules in JS](Rewrite-1.1.7#the-contract)).
4. Every component draws with the theme variables alone, never with a colour of Tailwind's palette, and opens its overlays in React Aria's portal, never in the browser's top layer ([UI modules in JS](Rewrite-1.1.7#react)).
5. The components' tests run in blockr.ui, without core.
6. A package draws any icon of the Lucide that blockr.ui pins without a change to blockr.ui, and a page loads only the icons that its packages import ([The icons](#the-icons)).

## Today

On main, blockr.ui offers no components in React: its widgets sit on `window.Blockr`, and its R helpers draw into Shiny UIs ([UI kit and design system for the client](Rewrite-1.7#today)).
On `js-state`, at `79507c4`, core's React SDK holds the components, built after React Aria's Tailwind starter kit ([starters/tailwind/src](https://github.com/adobe/react-spectrum/tree/react-aria-components%401.22.1/starters/tailwind/src)).
They take 6,473 lines of TypeScript, without their 16 files of tests, and `@blockr/core/react` exports them beside core's hooks ([srcts/react/index.ts](https://github.com/BristolMyersSquibb/blockr.core/blob/79507c4047268930ead351863d588035488fc887/srcts/react/index.ts)).
By folder, the parts of React Aria that they draw with take 258 lines, the inputs 4,634, the overlays 619, the layout 407, the trees 246, the table 174, the grid list 73, and drag and drop 62.

They import five things from the rest of core:

- The type `Bound`, from core's hooks ([srcts/react/hooks.ts#L61-L74](https://github.com/BristolMyersSquibb/blockr.core/blob/79507c4047268930ead351863d588035488fc887/srcts/react/hooks.ts#L61-L74)).
- The type `Json`.
- The classes in `srcts/styles`, under core's prefix, `bc`.
- The helpers `jsonEqual()` and `own()`.
- The helper `strings()` of core's binding, with which a select of several reads its picks from the value of its `bound`.

Their tests import more of core: its stubs of the hosts, the hooks `useValue()` and `useRequest()`, the binding's `PAUSE`, and the helpers in `srcts/testing` that act on the components as a user does, such as one that types into a field and one that picks rows of a select.
Besides the components' own tests, 32 of core's other test files use those helpers.
Core exports none of them, so the dock's tests write their own `type()`, `press()`, `find()` and `openMenu()`, and the assistant's write their own `type()` and `press()` ([options-sidebar.test.tsx#L317-L322](https://github.com/BristolMyersSquibb/blockr.dock/blob/5d9a4764709d0e3a391117855c0434cf06034bfb/srcts/modules/dock/options-sidebar.test.tsx#L317-L322), [views-menu.test.tsx#L159-L163](https://github.com/BristolMyersSquibb/blockr.dock/blob/5d9a4764709d0e3a391117855c0434cf06034bfb/srcts/modules/dock/views-menu.test.tsx#L159-L163), [chat.test.tsx#L225-L238](https://github.com/BristolMyersSquibb/blockr.assistant/blob/4a3142df3016309a8ba38776b17f221e6d70de64/srcts/chat/chat.test.tsx#L225-L238)).

They draw with core's theme, and some of them with colours of Tailwind's palette, as [The theme variables](Rewrite-1.7.2#today) counts.

React Aria's starter kit draws its icons from Lucide, a set of some 2,100 icons, through its package `lucide-react`, such as the chevron of its select ([Select.tsx#L2](https://github.com/adobe/react-spectrum/blob/react-aria-components%401.22.1/starters/tailwind/src/Select.tsx#L2)).
Core's React SDK draws icons of its own in their place, such as a chevron, a tick and a cross in `inputs/icons.tsx` ([srcts/inputs/icons.tsx](https://github.com/BristolMyersSquibb/blockr.core/blob/79507c4047268930ead351863d588035488fc887/srcts/inputs/icons.tsx)).
The dock and the assistant draw their own as well, the dock in the shapes of blockr.ui's icons on main, since blockr.ui offers the client none ([icons.tsx#L1-L6](https://github.com/BristolMyersSquibb/blockr.dock/blob/5d9a4764709d0e3a391117855c0434cf06034bfb/srcts/modules/dock/icons.tsx#L1-L6)).

## Proposal

### The first set

The first set is every component that core's React SDK holds on `js-state`, each with React Aria's props and those that the starter kit adds, such as `label`:

| Group | Components |
|---|---|
| Fields | `TextField`, `NumberField`, `SearchField`, `TokenField` with `Token`, `Field`, `Form` and `FormLayout` |
| Picks | `Select` and `ComboBox`, each with its items and sections, `ListBox` with its items, `Autocomplete` with `useFilter`, `Checkbox`, `CheckboxGroup`, `Radio`, `RadioGroup`, `Switch`, `Slider`, `ToggleButton`, `ToggleButtonGroup`, and `TagGroup` with `Tag` |
| Dates and times | `DateField`, `TimeField`, `DatePicker`, `DateRangePicker`, `Calendar` and `RangeCalendar` |
| Colours | `ColorField`, `ColorPicker`, `ColorArea`, `ColorSlider`, `ColorWheel`, `ColorThumb`, `ColorSwatch`, and `ColorSwatchPicker` with its items |
| Buttons and files | `Button`, `FieldButton`, `DropZone`, `FileTrigger` and `Text` |
| Overlays | `Modal`, `Dialog`, `DialogTrigger`, `AlertDialog`, `Sheet`, `Popover`, `Menu` with its items, sections and triggers, `SubmenuTrigger`, `CommandPalette`, `Tooltip` with `TooltipTrigger`, `Toast` with its content, queue and region, `Heading`, `Keyboard` and `Focusable` |
| Layout | `Disclosure` with its header, panel and group, `Tabs` with `TabList`, `Tab` and `TabPanel`, `Toolbar`, `Separator`, `Breadcrumbs` with `Breadcrumb`, `Link`, `Meter` and `ProgressBar` |
| Collections | `Table` with its header, body, columns, rows and cells, `Tree` with `TreeItem`, `NavigationTree` with its parts, `GridList` with its parts, and `useDragAndDrop` with `DropIndicator` |

Each keeps its name and its props, so that core's UIs, the dock's and the assistant's change only their imports.
The one exception is `Stack`, which lays out the controls of a UI one below the other.
In blockr, a stack is a group of blocks ([Board objects](Rewrite-1.1.1#stacks)), so the component becomes `FormLayout`, as Shopify's Polaris names the component that does the same ([FormLayout.tsx#L18](https://github.com/Shopify/polaris/blob/3f7954ae42fabf26d63cee68c23ceebfd7ef0972/polaris-react/src/components/FormLayout/FormLayout.tsx#L18)).
It pairs with `Form` without being it: `Form` is React Aria's form element with its validation, while `FormLayout` only arranges controls, so a block's UI uses it without a form.
The overlays stack at the theme variable `--bk-z-index-overlay` ([The theme variables](Rewrite-1.7.2#the-defaults)).

Core keeps what binds a value or reads core's own types, in three entries of its own:

- Its hooks, and the helpers `reactModule()` and `outputRenderer()`, in `@blockr/core/react` ([UI modules in JS](Rewrite-1.1.7#react)).
- The function `controls()`, which draws bound inputs for a module written without React, in `@blockr/core/controls`.
- The component `NotificationList`, which draws core's notifications, and the block icon and status dot, in `@blockr/core/components` ([Drawing the board](Rewrite-1.1.8#the-block-icon-and-the-status-dot)).

The last two draw with blockr.ui's components.
The first imports nothing of blockr.ui, so that a UI that binds its values with core's hooks and draws with another kit loads no React Aria ([Building on blockr.ui](Rewrite-1.7.4#the-bundle)).

The components bring along what they use of the rest of core, as blockr.ui's own: the type `Json`, the classes of `srcts/styles` under `bk:`, and the helpers `jsonEqual()`, `own()` and `strings()`.
Core keeps its own copies for its own code.

Each component is rewritten onto the theme variables as it moves, in place of the colours of Tailwind's palette, as a component of the starter kit is when it is copied in ([UI kit and design system for the client](Rewrite-1.7#designed-against-tailwind)).
A component that blockr.ui adds later follows the starter kit wherever the kit has one.

Beside its components, blockr.ui puts the whole of React Aria on the page, for what no component of blockr.ui does ([Building on blockr.ui](Rewrite-1.7.4#the-build-preset)).
So the first set needs nothing beyond the components of core's React SDK.
It keeps the parts of React Aria that core's React SDK exports as they are, such as `Autocomplete`, `Text` and `Focusable`, so that a UI that draws with them changes only its import.
A package imports React Aria's other components as `react-aria-components`, as core's menu of board actions does for its filter.
A package imports the hooks that those components are built from as `react-aria`, and the state that the hooks keep as `react-stately`.
A table that draws thousands of cells without hooks in each would use those.

### The icons

The icons of blockr's UIs are Lucide's, the set that React Aria's starter kit draws with (Today).
They are stroked lines with round caps, as 14 of the 19 icons of blockr.ui on main are ([UI kit and design system for the client](Rewrite-1.7#today)).
So a component keeps the starter kit's icons as it moves, in place of those that core's React SDK draws, and a package that needs an icon takes it from Lucide rather than drawing it.

Through an entry of its own, `@blockr/ui/icons`, blockr.ui offers every icon of Lucide's package `lucide`, at the version that blockr.ui pins, under the names that `lucide` exports, such as `Pin` and `Trash`.
Each is the icon's shape as data, which the component `Icon` of `@blockr/ui` draws:

```tsx
// In the package's vendor file:
export { Pin } from "@blockr/ui/icons";

// In a module of the package:
import { Icon } from "@blockr/ui";
import { Pin } from "./vendor.ts";

<Icon icon={Pin} />
```

```ts
export function Icon(props: {
  icon: IconNode;      // the shape, from @blockr/ui/icons
  size?: number;       // its width and height in pixels, 14 unless given
  label?: string;      // what a screen reader says for it, which skips it unless given
}): ReactElement;

export function iconMarkup(icon: IconNode, size?: number): string;   // the same drawing as SVG markup
```

The component draws the shape in the colour of the text around it, with Lucide's round caps and joins, and a stroke of 1.875 on Lucide's grid of 24 pixels, which draws as thick as the 1.25 of today's icons on their grid of 16 (notes).
It hides the icon from screen readers unless it is given a label, since what holds an icon names what it does, as a button's label does.
A board action's `icon` is SVG markup, so core's board actions write theirs with `iconMarkup()` ([Board actions](Rewrite-1.1.16#a-board-action)).

The preset leaves `@blockr/ui` to the page's import map, but bundles the icons of `@blockr/ui/icons` that a package's vendor file re-exports ([Building on blockr.ui](Rewrite-1.7.4#vendor-files)).
So each package's build keeps only the icons that the package imports, and the code that draws them is on the page once, in blockr.ui's files.
A package draws a new icon without a change to blockr.ui, unless Lucide added it after the version that blockr.ui pins, which a release of blockr.ui then bumps.
Where Lucide renames an icon, it keeps the old name as an alias, as `TriangleAlert` for `TriangleExclamationPoint`, so that the import of a renamed icon still builds.
An icon that two packages import sits in the files of both, at about 300 bytes each (notes).
Serving each icon to a page once, however many packages import it, is a later project of the [Backlog](Backlog#each-icon-once-on-the-page).
The preset keeps it open by failing a build that imports one of Lucide's packages itself, so that every package imports its icons through `@blockr/ui/icons`.

### The interface `Bound`

An input takes the value that it shows and submits through its prop `bound`, an object of the interface `Bound`, which blockr.ui defines and core's `useValue()` returns ([UI modules in JS](Rewrite-1.1.7#react)):

```ts
export interface Bound {
  readonly value: Json | undefined;          // the value that the binding last gave the input to show
  readonly error: string | null;             // why the last submit was refused, which the input shows below itself
  get(): Json | undefined;                   // the value as it is held now
  commit(value: Json): Promise<boolean>;     // submits a pick at once, and resolves with whether it was taken
  unset(): Promise<boolean>;                 // clears the value, as for an arg without a default
  type(value: Json | undefined): void;       // takes what the user typed, which is submitted once the user pauses
  flush(): void;                             // submits what the user typed at once, as on Enter or as the user leaves the input
}
```

The interface names no host, no block and no board option, so the components hold nothing of core's.
What implements it for a host keeps the contract's rules, as core's binding does, which `useValue()` makes ([UI modules in JS](Rewrite-1.1.7#the-contract)):

1. The binding holds a value of the host's, and gives it to the input as `value`.
2. The input calls `commit()` as the user picks, `type()` as the user types, and `flush()` as the user presses Enter or leaves the input.
3. The binding waits for the user's pause before it submits what the user typed.
4. While the user types, the binding gives the input no value that the host announces.
5. Where the host refuses a submit, the binding gives the input why, as `error`, and the input shows it below itself.

So every input keeps the rules alike, whoever implements `Bound` for a host.
An input without a `bound` takes React Aria's value props instead, `value` with `onChange` or `defaultValue`, as a search field does whose value no host holds ([Glossary](Glossary)).
The interface leaves out the `release()` of core's binding, which core's hook calls as the input unmounts, so that an input never ends a binding that its caller made.

### Testing

The components' tests move with them and run in blockr.ui's CI, on Vitest and happy-dom, with the gates that every package's client has ([State in JS](Rewrite-1#conventions)).
The preset's check fails blockr.ui's own build where a component names a colour of Tailwind's palette, as it fails any package's build ([Building on blockr.ui](Rewrite-1.7.4#the-build-preset)).

For tests, blockr.ui exports `@blockr/ui/stubs`, as core exports its stubs of the hosts as `@blockr/core/stubs` ([UI modules in JS](Rewrite-1.1.7#testing)).
It holds two things:

- The stub of `Bound`, `stubBound()`, with the hook `useStubBound()`.
  The stub holds a value, records each value that an input commits, types and flushes, and refuses a submit with an error where a test asks it to.
  A component that a test draws binds an input to the stub through the hook, as a module's UI binds one to a host through core's `useValue()`.
  The hook gives the input a `Bound` of its own for each value and error that the stub holds, so that the input draws again as either changes.
  The stub is not a `Bound` itself, so TypeScript refuses to let an input take it directly.
  An input that took the stub directly would never draw again ([blockr.ui#125](https://github.com/BristolMyersSquibb/blockr.ui/pull/125)).
  So blockr.ui tests its inputs without core, and a package tests a component apart from any host.
- The helpers that act on the components as a user does, which move from core's `srcts/testing` (Today).
  For example, `type()` types into a field one keystroke at a time, and `picked()` opens a select's list and clicks the rows with the labels given.
  Others find an open menu and its items, or list the rows of a table, a tree or a grid list.
  They know where React Aria draws each part, such as a select's list at the end of the page's body.
  In blockr.ui, a change to a component and the change to its helper ship in the same release.
  The tests of core, the dock, the assistant and the block packages act on the components through them, in place of copies of their own.

Loading `@blockr/ui/stubs` also makes happy-dom do as a browser does where the components need it, as loading core's stubs does on `js-state` ([blockr.ui#125](https://github.com/BristolMyersSquibb/blockr.ui/pull/125)).

On `js-state`, 83 of the inputs' 140 tests bind an input through `useValue()` on core's stubs of the hosts (Today).
So they split as they move:

- A test of what an input does with its `bound` moves to blockr.ui, where it binds the input to the stub through `useStubBound()`: which value the input shows, when it calls `commit()`, `type()` and `flush()`, and where it shows `error`.
- A test of the binding's rules stays in core, with core's stubs of the hosts and `useValue()`: the pause before a submit, the value that the input shows while the user types, and the error of a submit that the host refuses ([UI modules in JS](Rewrite-1.1.7#testing)).

## Open questions

None.

<details><summary>Notes for implementers</summary>

- The components at `79507c4` are in `srcts/aria`, `srcts/inputs`, `srcts/overlays`, `srcts/layout`, `srcts/dnd`, `srcts/gridlist`, `srcts/table` and `srcts/tree`, with the classes that they share in `srcts/styles`, and their tests beside them as `*.test.tsx`.
- The helpers that read a `Bound` move with the inputs: `useTyped()` in `inputs/inputs.tsx`, `useBoundDate()` in `inputs/bounddate.ts` and `useDragged()` in `inputs/colors.ts`.
- The icons of `inputs/icons.tsx`, `Chevron`, `ChevronRight`, `Tick`, `Dash`, `Cross` and `Magnifier`, and the grip of `DragButton` in `dnd/dnd.tsx` give way to Lucide's `ChevronDown`, `ChevronRight`, `Check`, `Minus`, `X`, `Search` and `GripVertical`, as the starter kit's select draws `ChevronDown`, its checkbox `Check` and `Minus`, and its menu `Check` and `ChevronRight`.
  The icons that core's components draw by hand elsewhere give way to the starter kit's as well.
  The chevrons of the number field's steppers become `ChevronUp` and `ChevronDown`, and those that page the calendar `ChevronLeft` and `ChevronRight`.
  The calendar on the date picker's button becomes `Calendar`, the icons of the dialog that asks `CircleExclamationPoint` and `Info`, and the meter's warning `TriangleExclamationPoint`.
  The table's sort arrow becomes `ArrowUp`, and the markers of the disclosure and the tree `ChevronRight` ([blockr.ui#125](https://github.com/BristolMyersSquibb/blockr.ui/pull/125)).
- The package `lucide` holds each icon as data of its type `IconNode`, a list of SVG elements with their attributes, while `lucide-react` wraps each in a component of its own.
  The entry `@blockr/ui/icons` re-exports the icons of `lucide`, their aliases and the type `IconNode`, but neither `icons`, the object that holds all of them, nor the functions of `lucide`, such as `createIcons()`.
- With esbuild 0.28.2 and Lucide 1.79.0, whose 2,104 icons take 605 KB minified and 130 KB gzipped at level 9, a file that imports three of them through an entry that re-exports them all bundles to 920 bytes minified and 471 gzipped.
- A stroke of 1.875 on Lucide's grid of 24 pixels and one of 1.25 on a grid of 16 both draw 1.09 pixels wide at 14 pixels, while Lucide's default of 2 would draw 1.17.
- The tests that bind through `useValue()` are all of `inputs/inputs.test.tsx` and `choices.test.tsx`, most of `colors.test.tsx`, `select.test.tsx`, `searchfield.test.tsx` and `slider.test.tsx`, and a few of `combobox.test.tsx` and `dates.test.tsx`.
- Core's `Binding`, in `srcts/binding/binding.ts`, has `release()` beside the members of `Bound`, and `PAUSE`, the 500 ms that it waits after the last keystroke before it submits.
- The helpers that move to `@blockr/ui/stubs` are those of `srcts/testing/inputs.ts`, `select.ts`, `overlays.ts` and `rows.ts`, and `step()` and `draw()` of `react.ts`.
  The `mountReact()` of `react.ts` stays in core, since it mounts a module with core's `mount()`, and so does `requests.ts`, which holds the requests of core's stubs of the hosts.
  The parts of `srcts/testing/dom.ts` that the components need move as well.
  Its `IntersectionObserver`, which reports every element in view for core's basic frontend, stays in core.

</details>
