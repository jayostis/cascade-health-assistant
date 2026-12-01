# For an agent building on this app

To add a screen:

1. Give it an address in `addresses.ts`. A path that starts with none of
   `pods/`, `tables/` and `encrypted-pods/` also goes in `SCREENS` there, or
   a link to it loads the page again instead of moving in place.
2. Write it in a file of `src/`: its loader in `screen(…)`, its `…Screen` and
   its `…Page`.
3. Give it a route in `App.tsx`, `leaf(path, loader, Screen)`, which gives it
   the steps and the shell. A step of its own is one more entry of `STEPS` in
   `src/actions.tsx`.
4. An operation of PodApi it needs that the screens do not call yet: its line
   in `PodApi` of `src/api.tsx`. A new operation is a function of
   `podApi(host)` in `pod-api.ts`, its input's schema in `server/inputs.ts` and
   its route in `server/api.ts`; the Node target's typed client then knows its
   input and output, and the browser target calls it in the page.

Without Preflight, what Tailwind's docs assume is not so here: every `<button>`
starts as the accent button of `@layer base`, so a utility-styled button keeps
a 1 px accent border unless it says `border-0` or another `border-*`; `ul` and
`ol` keep their bullets and padding; `p`, `h3` and `dl` keep the browser's
margins and sizes. A semantic class the tests
select by must not be a utility's name (`grid`, `table`, `hidden`, `block`).

Stop the app's server
with Ctrl+C in its terminal, or by the process you started, never by killing
every Node process.

Before changing the app, read the full guide, the version matching the package
installed: `node_modules/cascade-runtime/guide/AGENTS.md`.

An app never:

- writes a pod's files, or reads them but through `ask`;
- parses Turtle: it asks a question instead;
- names a thing: it uses the guide's placeholders and the IRIs calls return;
- imports or claims what the person has not said is theirs.

## WebMCP, the doors and the tiers

On both targets the page offers a browser agent the same tools on every screen, through the browser's
`document.modelContext` where it has one (`WebTools` in `src/tools.ts`, mounted once in `App.tsx`; with none, the page
offers nothing). The tools are the whole of `TOOLS`, every tool by its tier:

- **free** tools run at once: the reads, and the `open_*` tools, which move the app in place through the router, as a
  click does, and answer once the screen they open is drawn.
- **ask** tools (`make_pod`, `check_tables`, `set_world_date`) show the page's own box (`useConfirm` in
  `src/confirm.tsx`), one at a time, which the chat's writes use too. Allow runs the write as the
  route's action, which reads the screen again; Cancel, or leaving the pod, answers `{ refused: "The person said no" }`
  and writes nothing.
- the **never** list (`NEVER` in `tools.ts`) is no tool in any door.

The list is one, whatever door offers it: WebMCP (`src/tools.ts`) offers every tool. The Node bundle
carries no runtime, so its page gets the reads from the server: `GET /tools` lists them and `POST /tools/<name>` runs
one (`server/tools.ts`), while the browser target runs them in the page (`reads` of `src/hosts/browser.ts`).

To add a tool:

- one the page runs itself (it moves the app, or writes after the person's Allow): one entry in `PAGE_TOOLS` in
  `said.ts`, with `run(api, input, door)` calling only PodApi's operations and moving through `door.open`. A write
  also needs an entry in `ACTIONS` in `src/confirm.tsx`. Every door then offers it.
- one the server runs (a read) that any app would want: one entry in `TOOLS` of `cascade-runtime/tools`, which `tools.ts`
  takes whole. One only this app has (`worth_a_look`): one entry in `tools.ts`, with `tier: "free"`. Both targets' WebMCP
  offer it, the Node page through `/tools`, and so does every door an add-on adds.

Either way, add its row to the `RUNS` table in `test/tools.test.ts`, which fails for a tool with none.
