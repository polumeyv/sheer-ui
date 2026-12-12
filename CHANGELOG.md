# sheer-ui

## 0.7.0

### Minor Changes

- [#127](https://github.com/polumeyv/sheer-ui/pull/127) [`89a2fcf`](https://github.com/polumeyv/sheer-ui/commit/89a2fcf29104c0d41838773c9bc2180e5047a0e6) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - feat: a `DataTableContent` narrower than 42rem stacks the cells of columns marked `meta.narrow: 'stack'` under the first data column and drops columns marked `'hide'`, instead of scrolling sideways.

### Patch Changes

- [#127](https://github.com/polumeyv/sheer-ui/pull/127) [`89a2fcf`](https://github.com/polumeyv/sheer-ui/commit/89a2fcf29104c0d41838773c9bc2180e5047a0e6) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - fix: a sortable `DataTableContent` header label lines up with the cells of its column.

## 0.6.0

### Minor Changes

- [#125](https://github.com/polumeyv/sheer-ui/pull/125) [`328a20c`](https://github.com/polumeyv/sheer-ui/commit/328a20c049af40e60ebd7a451a1ad10c6523027b) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - fix: a floating surface asked for `left` or `right` moves below or above its anchor when neither side fits, instead of overflowing the viewport.

- [#109](https://github.com/polumeyv/sheer-ui/pull/109) [`1619af2`](https://github.com/polumeyv/sheer-ui/commit/1619af28440cd7dbbb316d71348dbbbce4a86abb) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - breaking: `ScrollArea` is a native scroller (`scrollbar-color`, `scrollbar-width`, `scrollend`); `type`, `scrollHideDelay` and `orientation` stay, while `Viewport`, `Scrollbar`, `Thumb`, `Corner`, `viewportRef` and the scrollbar class props are gone. Children are laid out by the scroller itself, with no content wrapper between. The content props that native Popover, Tooltip, LinkPreview, Dialog and Sheet ignored are removed.

## 0.5.0

### Minor Changes

- [#119](https://github.com/polumeyv/sheer-ui/pull/119) [`585dea5`](https://github.com/polumeyv/sheer-ui/commit/585dea50e5549eca56665690ffde2a053dc228ed) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - feat: ship compiled `dist/` built by svelte-package; exports point at it instead of the TypeScript sources

## 0.4.3

### Patch Changes

- [#116](https://github.com/polumeyv/sheer-ui/pull/116) [`8ce9e01`](https://github.com/polumeyv/sheer-ui/commit/8ce9e01d0624f6e367844042e48323c2cd124a71) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - Checkbox and Checkbox.Group engines take accessor-object options; `joinGroup` reads accessors; the escape layer takes getter options. No public change.

- [#117](https://github.com/polumeyv/sheer-ui/pull/117) [`9c5f1f6`](https://github.com/polumeyv/sheer-ui/commit/9c5f1f6812e7f368301c72765cd65de5518ddbad) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - Popover and LinkPreview engines take accessor-object options; the native popover lifecycle reads the same plain shape. No public change.

- [#114](https://github.com/polumeyv/sheer-ui/pull/114) [`7b772c0`](https://github.com/polumeyv/sheer-ui/commit/7b772c05440eb6eccb87d9eb9833df24404343a5) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - Separator, Progress, Meter, Toggle and Avatar engines take accessor-object options over the component props instead of per-prop boxes. No public change.

- [#118](https://github.com/polumeyv/sheer-ui/pull/118) [`5ba953e`](https://github.com/polumeyv/sheer-ui/commit/5ba953e5f92259e0a8a81029e73ced93101dfbcb) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - Tooltip and Dialog engines take accessor-object options; no public change.

## 0.4.2

### Patch Changes

- [#102](https://github.com/polumeyv/sheer-ui/pull/102) [`f3b20c7`](https://github.com/polumeyv/sheer-ui/commit/f3b20c7cf22a30141a0918d3bcf5f1a9fed1d8fe) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - Accordion runs on the shared selection engine: single/multiple mode is fixed at mount, and `bind:value` without an initial value no longer throws; it repairs to the mode's empty selection, like ToggleGroup. Public props are unchanged.

- [#108](https://github.com/polumeyv/sheer-ui/pull/108) [`f14198b`](https://github.com/polumeyv/sheer-ui/commit/f14198b33953128654b4db4e6b1d7871a56ea109) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - The box module is down to `boxWith`, `repairBindable` and two structural types (`{ current }`); `bindableWith`, the unused `Box`/`MaybeGetter`/`get` and the symbol branding are gone. No public change.

- [#106](https://github.com/polumeyv/sheer-ui/pull/106) [`b7a78af`](https://github.com/polumeyv/sheer-ui/commit/b7a78af4101368b531b1d663e539468a3e18ac33) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - Floating anchors are read through getters instead of boxes: the trigger attachment, `customAnchor`, and the context menu's pointer rect each hand the floating root a function, and the context menu's virtual anchor is one stable object whose rect tracks the pointer. `simpleBox` is gone. No public change.

- [#105](https://github.com/polumeyv/sheer-ui/pull/105) [`e751058`](https://github.com/polumeyv/sheer-ui/commit/e75105880448376e04afc282e309561aea46f148) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - NavigationMenu `skipDelayDuration` now works: after a hover menu closes, entering another trigger within that window opens after the short in-menu delay instead of the full `delayDuration`.

- [#104](https://github.com/polumeyv/sheer-ui/pull/104) [`ff81c27`](https://github.com/polumeyv/sheer-ui/commit/ff81c2709b1a66c239007606a829192be9e60254) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - Internal state moves from boxes to rune fields; dead navigation-menu skip-delay and tooltip transit paths are removed; no public change.

- [#111](https://github.com/polumeyv/sheer-ui/pull/111) [`d30be7c`](https://github.com/polumeyv/sheer-ui/commit/d30be7c931feb8460c3b89bc3c6a87ad433bc9ef) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - The roving-focus group and item take getter options instead of boxes; the seven engines that feed them pass plain closures. No public change.

- [#112](https://github.com/polumeyv/sheer-ui/pull/112) [`3754c63`](https://github.com/polumeyv/sheer-ui/commit/3754c63e78ddee8a4eb617db20699e74b1d33d54) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - Tabs and Pagination engines take accessor-object options over the component props instead of per-prop boxes. No public change.

- [#110](https://github.com/polumeyv/sheer-ui/pull/110) [`ba8240c`](https://github.com/polumeyv/sheer-ui/commit/ba8240c3897c899258febc783130646419f312d3) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - ToggleGroup and Toolbar.Group engines take their options as one accessor object over the component's props instead of per-prop boxes; the shared selection item does the same. No public change.

## 0.4.0

### Minor Changes

- [#100](https://github.com/polumeyv/sheer-ui/pull/100) [`c7117f0`](https://github.com/polumeyv/sheer-ui/commit/c7117f0c8c383dbeaaa8b9fe5de192f3bc875061) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - The data table's `sorting` and `columnFilters` are written directly and a page index only holds for the sorting and filters it was set under, so `setSorting`, `setColumnFilters` and `resetColumnFilters` are gone; `selectedRowIds` is the live `SvelteSet`, replacing `setSelectedRowIds`; a column's `filterValue` is a get/set property, replacing `setFilterValue`. The toolbar's search input no longer re-applies the filter on `change`.

## 0.3.1

### Patch Changes

- [#97](https://github.com/polumeyv/sheer-ui/pull/97) [`42965df`](https://github.com/polumeyv/sheer-ui/commit/42965df85b7746df1aa5ff52f141bc7142a2ac01) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - Without CSS anchor positioning (iOS Safari 18, Firefox ESR 140) popovers, tooltips, menus and selects center on screen with a fitted box instead of rendering at the top-left or edge to edge.

## 0.3.0

### Minor Changes

- [#95](https://github.com/polumeyv/sheer-ui/pull/95) [`afa57b3`](https://github.com/polumeyv/sheer-ui/commit/afa57b31702c818a7253bef844d6ca86c7cc6a4b) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - Toggle-group and toolbar group share one selection engine instead of mirrored single and multiple state classes. A `value` bound to `undefined` after mount is repaired to the mode's empty selection, as Select's is.

## 0.2.0

### Minor Changes

- [#92](https://github.com/polumeyv/sheer-ui/pull/92) [`224049c`](https://github.com/polumeyv/sheer-ui/commit/224049cbf94b13effff32ab600a3a70cab4dff7c) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - Menu checkbox items keep the menu open after a toggle; plain and radio items close it. The `closeOnSelect` prop is gone: `event.preventDefault()` in `onSelect` keeps an item from closing while the toggle or selection still happens, and writing `open` on the cell the root's children snippet receives closes it. The unread `textValue` item prop is gone. A data-table column's `isVisible` is a settable property that consumers `bind:checked` to; `toggleVisibility` is gone.

- [#91](https://github.com/polumeyv/sheer-ui/pull/91) [`ccde7be`](https://github.com/polumeyv/sheer-ui/commit/ccde7be5f38861e2c6b863e972d1d7c428ee2b16) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - Sidebar: the viewport is read from the desktop panel's CSS display instead of a JS media query; both surfaces render on every viewport and the content renders once. `useSidebar()` drops `openForViewport` and gains `sheetOpen`, `closeSheet` and `desktopPanels`; `Sidebar.Root`'s `ref` is always the desktop panel. The panel and its `data-state` / `data-collapsible` attributes are in the DOM below `md` too, only hidden by CSS, so a `:has()` or `peer` rule keyed on them (shadcn's `group-has-data-[collapsible=icon]/sidebar-wrapper:h-12` header) now matches on a phone and wants an `md:` prefix. A sheet left open while widening closes and stays closed when narrowing again.

### Patch Changes

- [#94](https://github.com/polumeyv/sheer-ui/pull/94) [`35db768`](https://github.com/polumeyv/sheer-ui/commit/35db7683342fab365cfe85c324f1c836dd5025d7) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - A menu item's pointer-down flag resets on pointer-up, so a press started on the trigger and released on an item that was clicked earlier in the same page still selects it. A keyboard select that keeps the menu open no longer leaves keyboard mode, so the highlight stays put when the pointer drifts.

## 0.1.0

### Minor Changes

- [#87](https://github.com/polumeyv/sheer-ui/pull/87) [`1f8f98d`](https://github.com/polumeyv/sheer-ui/commit/1f8f98dc4037a5a689494088912923fc1c9aa309) Thanks [@Nic-Polumeyv](https://github.com/Nic-Polumeyv)! - The package is `sheer-ui` and publishes to npm. It was `@polumeyv/ui`, private, consumed only as workspace source.
