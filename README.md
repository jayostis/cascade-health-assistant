# Health assistant

A chat with a model over a person's health records, kept in a
[Cascade](https://github.com/the-cascade-protocol/cascade-runtime-js) pod. The model runs
from the app's Node server, which holds its key, and is assumed to be
connected. The design and the plan are
[the-cascade-protocol/cascade-vocabulary#337](https://github.com/the-cascade-protocol/cascade-vocabulary/issues/337).

Status: a draft, started from the plain app that
[`create-cascade-app --with chat`](https://github.com/the-cascade-protocol/cascade-starter-kit)
makes. Nothing here is fit for clinical use, and every person in it is made up.

```sh
git clone git@github.com:jayostis/cascade-health-assistant.git
cd cascade-health-assistant
npm ci
npm run model   # choose the model the chat uses; the key is kept in .env
npm start       # then open http://127.0.0.1:3000/
```

The first `npm start` loads the sample, Priya Natarajan's pod, and opens on it;
`npm run reset` loads it again. Ask the chat a question about her records.
`npm run model` is needed only to run the chat; the tests and CI need no key.

## The sample

The app opens on one pod, `priya-natarajan-eval-case`: the 16 downloads of the
`priya-natarajan` case of the evals in
[cascade-runtime-js](https://github.com/the-cascade-protocol/cascade-runtime-js)
(`packages/evals/cases/priya-natarajan/`), committed in
`samples/priya-natarajan-eval-case/` as the case generated them, and imported in
the order its `case.json` names (`sample.ts`). The case's key lists the six
gaps planted in her records; two of the downloads are refused on purpose, and
`npm run reset` says so. `test/sample.test.ts` checks the folder against the
case's digest. It is not the vocabulary kit's pod of the same name
(`priya-natarajan`, nine downloads, no planted gaps), which this app no longer
loads; `npm run pod:load -- priya-natarajan` still loads that one.

The rest of the app is the starter's, whose
[README](https://github.com/the-cascade-protocol/cascade-starter-kit/blob/main/app/README.md)
names its commands, tools and files.

## Chat with the pods in the app

Run `npm run model` once, then `npm start`: every page has a chat window, made
with [assistant-ui](https://www.assistant-ui.com) over the
[Vercel AI SDK](https://ai-sdk.dev). Ask "find anything interesting" and while it works one line under your question says
what it is doing ("Looking at lab results after ondansetron…"), with Stop beside it. Then
comes the answer, and under it one folded line with the check's verdict ("Checked against
your records · 5 facts confirmed · 1 step", or "Not checked: …"). Open it for a card for
each point it makes with the pod's own records behind each fact, and after them "What it
looked at", the steps it took. Ask it to "open
Ines Calloway's pod" and the app goes there, with your chat open. Stop ends the model's
answer. Chats are
kept by your browser, under the pod they are about, and an encrypted pod's are
kept nowhere. Each question goes to the
model you chose with the newest part of the chat (its last 24,000 characters)
and what its tools read from the pod. Without a model the
window only says to run `npm run model`. The chat reads, and moves the app; when
the model asks to make a pod, check the tables or move the world's date, the
page asks you first, and Cancel tells the model no. The chat is the Node
app's only: `npm run browser` has none.

An empty chat offers up to four questions worked out from the pod's own records
(not by a model), such as "Did LDL cholesterol change after atorvastatin 20 MG Oral Tablet
started?", and each What changed card, each trend and each entry has an "Ask
about this" button that opens a new chat about that one thing, named at the top
of the chat. The model is told to explain the thing, never the person.
