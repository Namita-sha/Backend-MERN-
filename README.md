# PEARL — Full Interview Answer Bank
*Answered in first-person, interview style, using PEARL (my luxury fashion e-commerce MERN project) as the concrete example wherever it applies.*

---

## SECTION 1 — MongoDB

**Q: Why did you choose MongoDB over SQL for this project?**
Products in PEARL don't have a fixed, uniform shape — a shirt has size/color, an accessory doesn't, and the `tags` array I use to feed the AI stylist varies in length per product. Forcing that into rigid SQL columns would mean a lot of nullable fields or extra join tables for something that's naturally just "a document with some optional fields." Mongo lets the schema flex per-product while I still get validation through Mongoose. For strictly relational data like Orders (user → line items → totals) I still lean on Mongoose's schema validation, so I'm not saying "no rules," just "no rigid table structure."
*Why not always Mongo:* if PEARL needed heavy multi-table reporting (e.g., finance-grade order reconciliation across many related entities), SQL's joins and transactions would be the safer default. For a product catalog + cart + orders app, Mongo was the faster, more natural fit.

**Q: What is a document vs a collection?**
A document is a single JSON-like record (one BSON object) — in PEARL, one product, one user, one order. A collection is the group of documents of the same general type, like the `products` collection or `orders` collection — roughly analogous to a table in SQL, except documents in the same collection don't have to share an identical shape.

**Q: Difference between embedding and referencing — when would you use which?**
Embedding puts related data directly inside the parent document (fast reads, no join, but can duplicate data). Referencing stores just an ObjectId pointing to another document (normalized, avoids duplication, but needs a `.populate()` or `$lookup` to resolve).
In PEARL I use **both**, deliberately:
- `Order` **embeds** a price snapshot per line item (`{ product, quantity, price }`) instead of only referencing the live Product — so if I later change a product's price, historical orders don't silently change their totals. That's a correctness decision, not a performance one.
- `User.wishlist` **references** Product by ObjectId, because a wishlist item should always reflect the *current* price/image/stock of that product — you want it live, not frozen.
Rule of thumb I use: embed when the data is a snapshot-in-time or always accessed together; reference when the child needs to stay independently up to date or is reused across many parents.

**Q: What is `_id` and `ObjectId`? How is it generated?**
`_id` is the primary key MongoDB auto-assigns to every document unless you specify one. Its default type is `ObjectId`, a 12-byte value encoding a 4-byte timestamp, a 5-byte random/machine identifier, and a 3-byte incrementing counter — so it's globally unique and roughly sortable by creation time without a database round trip to generate it.

**Q: How do you define relationships in MongoDB (1:1, 1:many, many:many)?**
There's no foreign-key constraint like SQL; relationships are a schema-design choice using ObjectId refs (or embedding).
- 1:1 — e.g., a User and a Profile — usually embed since it's a small, tightly-coupled amount of data.
- 1:many — e.g., a User and their Orders — reference from the "many" side (`Order.user`), so I'm not capping how many orders a user can have inside one document (documents have a 16MB size limit).
- many:many — e.g., Products and Tags, or in PEARL's case Products appearing across multiple Collections — reference with an array of ObjectIds on one or both sides.
In PEARL specifically: `User.wishlist` is 1-to-many (array of Product refs), and `Order` is many orders to one user via `Order.user`.

**Q: What is an aggregation pipeline? Name a few stages you've used.**
It's a series of stages that transform documents step by step inside the database, instead of pulling everything into Node and processing it in JS. Common stages: `$match` (filter, like a WHERE clause), `$group` (like SQL's GROUP BY, e.g., total sales per category), `$lookup` (a join), `$project` (reshape/select fields), `$sort`.
*Honest answer for PEARL:* I didn't need a heavy aggregation pipeline in production — product filtering is handled with simple query params (`?gender=&category=&search=`) and Mongoose's `.find()`, and order-to-product relationships are resolved with `.populate()` rather than `$lookup`. If PEARL needed an analytics dashboard (revenue per category, best-sellers over time), that's exactly where I'd reach for `$match` + `$group` next.

**Q: What is `$lookup` used for?**
It's Mongo's equivalent of a SQL join — it lets you pull in documents from another collection based on a matching field, inside a single aggregation query, instead of doing two separate queries and joining them in application code. I'd use it over `.populate()` when I need the join *combined* with other aggregation stages (grouping, filtering) in one database round trip — `.populate()` is simpler but is really just "run a second query for me," it doesn't participate in `$group`/`$match` pipelines.

**Q: How do indexes work in MongoDB? How do you create one?**
An index is a separate, sorted data structure (B-tree, by default) that lets Mongo find matching documents without scanning the whole collection — same idea as a book's index vs reading every page. `_id` is indexed automatically. You create one with `db.collection.createIndex({ field: 1 })` or in Mongoose via `schema.index({ field: 1 })`, or `unique: true` on a schema field (which is what enforces unique emails on `User` in PEARL).
*Why it matters for PEARL:* the product search/filter (`?search=`) is a prime candidate for a text index if the catalog grows — right now it's small enough that a regex scan is fine, but that's exactly the kind of "what breaks at 10x scale" answer interviewers want (see Section 8).

**Q: What is Mongoose? Why use it over the native MongoDB driver?**
Mongoose is an ODM (Object Document Mapper) that sits on top of the native driver. It gives you schemas with type enforcement and validation, middleware/hooks, and a cleaner query API with method chaining, instead of hand-writing raw BSON queries and manually validating every field yourself. For PEARL, I wanted `required`, `unique`, and custom validators declared once on the User/Product/Order schemas rather than re-checked in every route.

**Q: What are Mongoose schemas and models — difference?**
A schema is the *blueprint* — field names, types, validation rules (this is what I wrote for `User`, `Product`, `Order` in `/models`). A model is the *compiled, usable class* built from that schema (`mongoose.model('User', userSchema)`) — it's what you actually call `.find()`, `.create()`, `.save()` on. Schema defines the shape; model is the tool you interact with.

**Q: What is schema validation in Mongoose?**
Declarative rules on schema fields: `required: true` (must be present), `unique: true` (enforced via a unique index, e.g., email on `User`), and custom validators (a function that returns true/false, e.g., password strength). It rejects a bad `.save()` before it ever hits the database, so I'm not scattering manual `if` checks across every route that touches that model.

**Q: What are Mongoose middleware/hooks? Give an example.**
Functions that run automatically before (`pre`) or after (`post`) an operation like `save`. Classic example, and one I use conceptually in PEARL: a `pre('save')` hook on `User` that bcrypt-hashes the password right before it's written to the DB — so every code path that creates or updates a user automatically gets a hashed password, instead of relying on every route author to remember to hash it manually. That's the real value: moving a cross-cutting rule out of the route and into the model itself.

**Q: Difference between `findOneAndUpdate` and `updateOne`?**
`updateOne` returns a write result (matched/modified counts) — it doesn't give you the document. `findOneAndUpdate` returns the actual document (by default the *pre*-update version, unless you pass `{ new: true }` for the post-update version). In PEARL, when I update an order's status after payment verification, I'd want `findOneAndUpdate(..., { new: true })` if I needed to immediately return the updated order to the frontend in the same request — otherwise `updateOne` is cheaper when I don't need the document back.

**Q: What is `.populate()`? What problem does it solve?**
When you reference another document by ObjectId, the raw query result only gives you that ID, not the actual data. `.populate('field')` tells Mongoose to run a second query and swap the ObjectId for the real document. PEARL's OrdersPage does exactly this — "populated product details per line item" — so the order history can show the product's name/image, not just a raw ID.

**Q: Is MongoDB ACID compliant?**
Yes — since MongoDB 4.0, multi-document transactions are fully ACID-compliant, not just single-document operations (which were always atomic). People trip on this because older MongoDB was known for single-document-only atomicity, but that's no longer the limitation. I didn't need multi-document transactions in PEARL since the Razorpay flow's "only mark paid after signature verification" is naturally a single atomic write, but I'd reach for a transaction if, say, I needed to decrement stock *and* create the order atomically together.

**Q: What is sharding and replication, conceptually?**
Replication = keeping multiple copies of the same data (a replica set) across different servers for redundancy and read scaling — if the primary node goes down, a replica is promoted automatically, and Atlas gives you this by default. Sharding = splitting one large collection *horizontally* across multiple servers by a shard key, so no single machine has to hold or query the entire dataset — that's a scaling strategy for when the data itself is too big for one node, not just for redundancy. PEARL's small product catalog on MongoDB Atlas doesn't need sharding, but it's running on a replicated cluster by default.

---

## SECTION 2 — Express.js

**Q: What is Express and why use it with Node?**
Express is a minimal, unopinionated web framework on top of Node's raw `http` module. Node alone gives you a bare request/response API; Express adds routing, middleware chaining, and request/response helpers (`req.body`, `res.json()`) without forcing an opinionated project structure the way something like NestJS would. For PEARL that meant I could build a REST API fast without fighting a framework's conventions.

**Q: What is middleware? Difference between application-level, router-level, and error-handling middleware.**
Middleware is a function with access to `(req, res, next)` that runs *during* the request lifecycle before the final handler. Application-level is mounted with `app.use(...)` and runs on every matching request across the whole app (e.g., PEARL's CORS setup in `server.js`). Router-level is the same idea but scoped to one `express.Router()` instance instead of the whole app. Error-handling middleware is the special 4-argument form `(err, req, res, next)` — Express recognizes it by that signature alone, and it's how PEARL would centralize "something threw, send a clean JSON error" instead of repeating try/catch boilerplate everywhere.

**Q: How does `next()` work?**
It hands control to the *next* middleware in the chain. If you don't call it (and don't send a response), the request just hangs forever — a mistake I've made once and it's a great "what bug taught you something" answer. Calling `next(err)` specifically skips all normal middleware and jumps straight to error-handling middleware.

**Q: How do you structure routes in a large Express app?**
PEARL splits by resource: `/routes` has one file per resource (`auth.js`, `products.js`, `orders.js`, `cart.js`, `ai.js`), each exporting an `express.Router()`, all mounted in `server.js` under their base path (`/api/auth`, `/api/products`, etc). That keeps `server.js` as a thin "wiring" file rather than a dumping ground for every route. At larger scale I'd add a controllers layer to separate "what HTTP verb/path triggers this" from "what the business logic actually does," but for PEARL's size, routers were the right level of separation without over-engineering it.

**Q: How do you handle errors globally in Express?**
A single error-handling middleware (4-arg signature) mounted last, after all routes. Every route either calls `next(err)` on failure or is wrapped so thrown errors get funneled there, and that one place decides status code + JSON shape for every error in the app — instead of each route hand-rolling its own `res.status(500).json(...)`.

**Q: What is `express.json()` / body-parser used for?**
It parses an incoming request's JSON body and populates `req.body`, since Express doesn't do this by default. PEARL specifically raises the JSON body size limit (`{ limit: '10mb' }`) in `server.js`, because the AI Stylist's photo-upload mode sends a base64-encoded image in the request body, and the default ~100kb limit would reject it outright.

**Q: How do you validate incoming request data?**
Either a schema library like Joi/express-validator run as middleware before the route handler, or Mongoose's own schema validation catching it at the `.save()` step. I use the latter approach in PEARL for most fields (`required`, `unique`), which works but pushes validation errors slightly later in the request lifecycle than a dedicated validation middleware would. If a form had complex cross-field rules, I'd add express-validator up front so bad requests fail fast before ever touching the database.

**Q: How do you implement authentication middleware (checking JWT)?**
`middleware/auth.js` in PEARL: pull the token out of `Authorization: Bearer <token>`, `jwt.verify()` it against `JWT_SECRET`, and if valid, attach the decoded payload as `req.user` for every downstream handler; if invalid/missing, respond 401 and never call `next()`. Every protected route just adds this middleware in its route definition (`router.post('/', protect, handler)`) instead of re-implementing token checks per route — one choke point, reused everywhere.

**Q: How do you handle file uploads in Express?**
Typically `multer`, which parses `multipart/form-data` and gives you `req.file`/`req.files`. PEARL actually sidesteps this for the AI photo feature — the frontend converts the image to base64 with `FileReader` and sends it as a normal JSON field instead of a multipart upload, which simplified the backend (no multer setup) at the cost of a larger request payload, which is exactly why the JSON body limit had to be raised to 10mb.

**Q: What is CORS and how do you enable it in Express?**
CORS (Cross-Origin Resource Sharing) is a browser security rule that blocks a frontend on one origin from calling an API on a different origin unless the API explicitly allows it via response headers. PEARL enables it with the `cors` package, but *not* a wildcard — since `credentials: true` is set (needed to send the JWT header properly), browsers refuse to pair wildcard origins with credentials, so `server.js` uses an explicit origin whitelist instead. This is also directly tied to the real production bug I hit (Section 8) — an `app.options('*', cors())` line crashed on an Express 5 upgrade, and I learned it was redundant anyway since `cors()` middleware already auto-handles OPTIONS preflight for every route on its own.

**Q: Difference between `app.use()` and `app.get()`/`app.post()`?**
`app.use()` mounts middleware (or a router) for *all* HTTP methods on a path (or every path if no path given) — it's about "run this for anything matching." `app.get()`/`app.post()` register a handler for one specific HTTP verb + path — it's the actual route endpoint. In PEARL, CORS/JSON-parsing middleware is `app.use()`; the actual `/api/products` GET endpoint is `router.get('/', ...)`.

**Q: How do you manage environment variables (dotenv)?**
`dotenv` loads a local `.env` file into `process.env` for local development (`JWT_SECRET`, `MONGO_URI`, Razorpay keys, Gemini API key). In production on Render, you don't ship a `.env` file at all — you set the same variable names directly in the platform's Environment tab, so the code (`process.env.X`) doesn't change between environments, only where the values come from. This is exactly what caused root-cause #2 of the production incident: the Razorpay keys existed locally in `.env` but were never added to Render's environment, so the SDK constructor threw the moment the file was imported.

**Q: How would you rate-limit an API in Express?**
Middleware like `express-rate-limit`, mounted either globally or on specific routes, tracking requests per IP (or per user, if authenticated) within a time window and returning 429 once the limit's hit. PEARL doesn't currently rate-limit anything — which is a real gap I'd flag proactively, especially on `/api/ai/style-me` since every call costs a Gemini API request, and on `/api/auth/login` to slow down brute-force attempts.

---

## SECTION 3 — Node.js

**Q: Is Node.js single-threaded? Explain the event loop.**
The JavaScript execution itself runs on a single thread, yes — but Node isn't purely single-threaded under the hood; I/O work is offloaded to the OS or a thread pool (via libuv) so the main thread never blocks waiting on it. The event loop is the mechanism that continuously checks: "is the call stack empty? If so, pull the next completed callback off the queue and run it." That's how Node handles thousands of concurrent connections without spawning a thread per request the way older server models did.

**Q: Difference between blocking and non-blocking code?**
Blocking code halts the entire thread until an operation finishes (e.g., `fs.readFileSync`) — nothing else can run meanwhile. Non-blocking code kicks off the operation and immediately returns control, with a callback/promise firing later when it's done (e.g., `fs.readFile`, any Mongoose query). PEARL's whole backend is non-blocking by nature — every Mongoose call and every Gemini/Razorpay API call is `await`ed, not run synchronously, so one slow AI request doesn't freeze the server for every other user.

**Q: What are callbacks, promises, and async/await — how do they relate?**
Callbacks are the original pattern: pass a function to be called when an async operation finishes. Promises are an object representing a future value, with `.then()`/`.catch()` instead of nested callbacks — solving "callback hell." `async/await` is syntax sugar *on top of* promises — it lets you write asynchronous code that reads top-to-bottom like synchronous code, while still being non-blocking underneath. PEARL's routes are all `async` functions using `await` on Mongoose/axios calls — I chose that over raw `.then()` chains purely for readability, especially in `routes/ai.js` where there are several sequential awaited steps (fetch products → call Gemini → re-query matched products).

**Q: What are the event loop's phases?**
Roughly, in order each tick: **timers** (`setTimeout`/`setInterval` callbacks whose time has elapsed), **pending callbacks** (some system-level callbacks deferred from the previous loop), **poll** (retrieve new I/O events, execute their callbacks — this is where most work happens and where the loop will wait if there's nothing else to do), **check** (`setImmediate` callbacks), and **close callbacks** (e.g., `socket.on('close')`). I know this at a conceptual level rather than needing to recite it perfectly — the practical takeaway that matters more day-to-day is that I/O callbacks and timers aren't guaranteed to fire in the order you might assume.

**Q: What is libuv?**
The C library underneath Node that actually implements the event loop and hands off async I/O (file system, networking, DNS) to the OS or to a background thread pool, then notifies Node's JS layer when work completes. It's the reason Node *can* be non-blocking despite JS itself being single-threaded — I don't interact with it directly, but knowing it exists explains *why* the async model works the way it does.

**Q: Difference between `process.nextTick()` and `setImmediate()`?**
`process.nextTick()` callbacks run *immediately* after the current operation, before the event loop continues to its next phase — even before I/O. `setImmediate()` callbacks run in the "check" phase, after I/O events in that loop iteration. In short, `nextTick` jumps the queue harder than `setImmediate`. Honestly, as a fresher-level answer: I know they exist and roughly when each fires, but I haven't needed either directly in PEARL — this is a case where I'd rather admit the limited hands-on depth than fake having used it.

**Q: How does Node handle concurrency if it's single-threaded?**
Via the event loop for I/O-bound concurrency (most of what a typical REST API does — DB queries, external API calls) — many requests can be "in flight" at once because none of them are blocking the thread while waiting. For genuinely CPU-heavy work (image processing, heavy computation) that *would* block the event loop, Node offers worker threads (separate JS threads) or child processes, since offloading to libuv's I/O thread pool doesn't help with pure CPU work. PEARL's Gemini image analysis is I/O-bound (waiting on an external API), not CPU-bound, so the normal async model is sufficient — I haven't needed worker threads.

**Q: What are streams? Why are they useful?**
Streams process data in chunks as it arrives instead of loading the entire thing into memory first — critical for large files, since reading a multi-GB file with `readFileSync` would blow up memory, but streaming it lets you process piece by piece. PEARL doesn't stream large files currently (the AI photo upload is base64 in a JSON body, capped at 10mb), but if I supported large product-image uploads directly, I'd stream the upload straight to storage rather than buffering the whole file in memory first.

**Q: `require` vs `import` — CommonJS vs ES modules?**
`require`/`module.exports` is CommonJS, Node's original module system — synchronous, resolved at runtime. `import`/`export` is the ES Modules standard — supports static analysis (so bundlers can tree-shake) and is resolved before execution. PEARL's backend uses CommonJS (`require`) since that's still the Node/Express default without extra config; the frontend (Vite/React) uses ES modules, since that's the browser/bundler standard — so the project genuinely uses both, just on different sides of the stack, which is a fair thing to point out if asked.

**Q: `npm` vs `npx`?**
`npm` installs and manages packages. `npx` executes a package's binary — either one already installed locally, or by downloading it temporarily if it isn't — without needing to install it globally first. PEARL's frontend was scaffolded with `npx create-vite` (or similar), which is the classic npx use case: run a one-off tool without permanently installing it.

**Q: How do you handle uncaught exceptions/unhandled promise rejections?**
`process.on('uncaughtException', ...)` and `process.on('unhandledRejection', ...)` are the global safety nets, but the *right* first line of defense is not needing them — wrapping async route handlers so errors are always caught and passed to Express's error middleware via `next(err)`, rather than letting them escape to the process level at all. This connects directly to PEARL's real production incident: the Razorpay SDK threw synchronously *at import time*, before any request handler even existed to catch it — which is exactly the kind of failure that global process-level handlers exist for, and exactly why "don't run third-party SDK constructors at import time" became the concrete lesson I took from it.

**Q: What is clustering in Node?**
Spinning up multiple Node processes (one per CPU core, typically via the built-in `cluster` module or a process manager like PM2), each running the same app, with an internal load balancer distributing incoming connections across them — this is how you use multiple cores despite each individual Node process being single-threaded. PEARL runs as a single instance on Render's free tier; clustering is exactly the kind of thing I'd bring up when asked "what would break first at 10x scale" (Section 8) — one process handling all traffic on one core is a real ceiling.

---

## SECTION 4 — React

**Q: Difference between props and state?**
Props are data passed *into* a component from its parent — read-only from the child's perspective. State is data a component owns and manages itself, and can change over time, triggering a re-render when it does. PEARL's `ProductCard` is a clean example of both: it receives `product` as a prop from `CategoryPage`, but manages its own local UI state for things like a hover effect internally.

**Q: What is the virtual DOM and why does React use it?**
A lightweight in-memory representation of the actual DOM. When state changes, React builds a new virtual DOM tree, diffs it against the previous one, and only applies the minimal set of real DOM updates needed — rather than re-rendering the whole page. Direct DOM manipulation is comparatively expensive; diffing in memory first and batching the real updates is what makes frequent UI updates (like PEARL's cart badge updating on every `cartUpdated` event) fast.

**Q: What are hooks? Explain `useState`, `useEffect`, `useContext`.**
Hooks let function components use state and lifecycle-like behavior without writing a class. `useState` gives a component local state and a setter that triggers a re-render. `useEffect` runs side effects (data fetching, subscriptions, manual DOM work) after render, and can clean up after itself. `useContext` reads a value from React Context without manually threading props down through every intermediate component.
Concrete PEARL example of `useEffect` with cleanup: `Navbar.jsx` subscribes to the `cartUpdated`/`wishlistUpdated` custom events on mount inside `useEffect`, and **must** return a cleanup function that removes those listeners on unmount — without it, every time Navbar remounted, a new listener would stack on top of the old ones, and a single cart update would fire the badge-update handler multiple times. That bug (or near-bug) is a great concrete story for "tell me about a React gotcha you ran into."

**Q: What is the dependency array in `useEffect`? What happens if you omit it vs leave it empty?**
It tells React *when* to re-run the effect — re-run only when one of the listed values changes. Omit it entirely and the effect runs after *every* render (usually a mistake). Leave it as an empty array `[]` and it runs exactly once, on mount — which is what PEARL's Navbar uses for its event-subscription effect, since it should subscribe once and never re-subscribe on every re-render.

**Q: What is prop drilling? How do you avoid it?**
Passing a prop down through several layers of components that don't actually use it themselves, just to get it to a deeply nested child that does — it makes intermediate components unnecessarily coupled to data they don't care about. Context API solves it for lower-frequency, broadly-needed data (auth user, theme) by letting a deep child read a value directly without every layer in between re-declaring it. Redux/Zustand solve it for more complex, frequently-updated global state with more structure (actions, reducers, devtools).
*Why PEARL avoids needing either heavily:* cart/wishlist state is deliberately **not** in React state at all — it lives in `localStorage`, with components that need to react to changes (Navbar, WishlistPage) subscribing to a browser `CustomEvent` instead. That's a real, considered trade-off: it sidesteps prop drilling and a Redux dependency entirely for what's really just two counters, at the cost of it not being "the textbook React way." I'd revisit that choice if cart logic grew more complex (stock validation, discounts across many components).

**Q: Controlled vs uncontrolled components?**
A controlled component's value lives in React state — the input's `value` prop is driven by state, and `onChange` updates that state, so React is the single source of truth. An uncontrolled component lets the DOM manage its own value internally, and you read it out via a `ref` only when needed (e.g., on submit). PEARL's `Auth.jsx` login/signup form is controlled — every field is tied to state so it can validate and toggle between login/signup cleanly.

**Q: What is React Router used for? How does client-side routing work?**
It maps URL paths to components without a full page reload — when the URL changes, React Router swaps which component tree is rendered, but the browser doesn't re-request the page from the server, so state outside `<Routes>` survives. That's exactly why PEARL's `Navbar`/`Footer` sit *outside* `<Routes>` in `App.jsx` — they're a persistent layout that shouldn't remount every time you navigate between category pages. React Router also carries state between routes via `navigate(path, { state })`, which PEARL uses to hand cart + total from `CartPage` to `CheckoutPage` without re-fetching it.

**Q: How do you make an API call in React and manage loading/error states?**
Typically inside `useEffect`, calling an Axios wrapper, with local state for `loading`, `error`, and `data`, updated as the request resolves or rejects. PEARL's `CategoryPage.jsx` does exactly this — calls `fetchProducts()`, and explicitly renders three different states (loading spinner, error message, empty-results message) rather than just assuming the happy path, since a product list can legitimately fail or come back empty.

**Q: `useMemo` / `useCallback` — when would you use them?**
`useMemo` memoizes a computed *value* so it isn't recalculated on every render unless its dependencies change. `useCallback` memoizes a *function reference* so it isn't recreated on every render — mainly useful to prevent unnecessary re-renders of memoized child components that receive that function as a prop. Honest answer: PEARL's component tree isn't deep or heavy enough anywhere to have needed either for a real performance problem — I'd reach for them if a component were re-rendering expensive computations or child trees unnecessarily, and I'd verify that with the React DevTools profiler first rather than optimizing blindly.

**Q: Difference between class components and functional components?**
Class components use `this.state`/`this.setState` and lifecycle methods (`componentDidMount`, etc.); functional components use hooks (`useState`, `useEffect`) to get the same capabilities with less boilerplate and no `this` binding gotchas. Functional + hooks is the modern default and everything in PEARL is written that way — I don't have a class component anywhere in the codebase.

**Q: What is the `key` prop and why is it important in lists?**
It gives React a stable identity for each item in a rendered list, so when the list changes (item added/removed/reordered), React can match old elements to new ones correctly instead of re-rendering the whole list or, worse, misapplying state to the wrong item. PEARL's product grids use each product's `_id` as the key — never array index, since index-based keys break exactly when the underlying data reorders or filters, which product lists frequently do.

---

## SECTION 5 — Auth (MERN-specific)

**Q: How did you implement authentication end-to-end?**
Signup: password is bcrypt-hashed (10 salt rounds) before it's ever saved. Login: `bcrypt.compare()` checks the submitted password against the stored hash; on success the server signs a JWT containing the user's ID with a 7-day expiry. The response deliberately excludes the password field entirely, even hashed. The frontend stores both the token and basic user info in `localStorage`, and an Axios request interceptor automatically attaches `Authorization: Bearer <token>` to every subsequent API call — so no route in the frontend has to manually remember to attach auth headers. Protected backend routes run through a single `auth.js` middleware that verifies the token and attaches `req.user` before the real handler runs.

**Q: Where do you store the JWT on the frontend — localStorage vs cookies? Pros/cons/security implications?**
PEARL stores it in `localStorage`. **Pros:** simple to implement, easy to manually attach via an Axios interceptor, works fine for a non-cookie-based CORS setup. **Cons/real security trade-off:** anything accessible to JS is readable by any script running on the page, so if PEARL ever had an XSS vulnerability, an attacker's injected script could read the token straight out of `localStorage` and exfiltrate it. An httpOnly cookie is *not* readable by JS at all, which closes that specific attack vector — but cookies bring their own complexity (CSRF protection becomes necessary, and `credentials: true` + explicit CORS origin config, which PEARL already needs anyway for the cookie-adjacent CORS setup). I'd say this honestly in an interview rather than pretend `localStorage` is best-practice: it was the pragmatic, simpler choice for a project this size, but httpOnly cookies are the more defensible choice for anything handling real financial data at scale — which is a fair thing to flag as a roadmap item, especially given PEARL does process real payments via Razorpay.

**Q: How do you protect a route on the backend?**
The `auth.js` middleware (Section 2) — `router.get('/orders', protect, handler)`. Verifying the token is the *only* choke point; every protected route reuses it rather than duplicating token-checking logic.

**Q: How do you protect a route on the frontend?**
A protected-route wrapper component that checks for a valid token/user in `localStorage` (or ideally checks against the backend, since a locally-present token doesn't guarantee it's still valid) before rendering its children, redirecting to `/login` otherwise. It's worth being honest here too: frontend route protection is a UX convenience, not a real security boundary — the backend middleware is the actual gate, since anyone can bypass frontend routing entirely by calling the API directly. I'd say that explicitly if asked, since conflating the two is a common junior-dev mistake.

**Q: How do you handle token expiry / refresh tokens?**
PEARL's JWT has a flat 7-day expiry with no refresh-token flow — when it expires, the user is simply logged out and has to log in again. A refresh-token setup (short-lived access token + longer-lived refresh token, with a dedicated endpoint to mint new access tokens) would give a smoother experience without re-prompting login every week, at the cost of more moving parts (refresh token storage, rotation, revocation on logout). That's a real, honest gap I'd name if asked "what would you improve" — 7 days flat was the simple choice for a project at this stage, not the production-grade one.

**Q: How do you hash passwords (bcrypt)? Why not plain text or plain encryption?**
`bcrypt.hash(password, 10)` — a one-way, salted hash. Plain text is obviously disqualifying (any DB breach exposes every password directly). Plain *encryption* (reversible, e.g., AES) is also wrong here because encryption implies you *can* decrypt it — meaning whoever holds the key could recover the original password, which you never actually need to do; you only ever need to *verify* a password matches, not read it back. Hashing is one-way by design, and bcrypt specifically adds a per-password salt and a deliberately slow (tunable) algorithm, which makes brute-forcing a stolen hash database meaningfully harder than a fast general-purpose hash like plain SHA-256 would.

---

## SECTION 6 — Deployment / DevOps

**Q: How did you deploy your MERN app?**
Frontend on Vercel, backend on Render, database on MongoDB Atlas — each piece on the platform best suited to it, and all three auto-deploy from GitHub pushes, so there's no manual deploy step in normal day-to-day work.

**Q: How do you manage environment variables in production vs development?**
Locally, `.env` + `dotenv` loads secrets into `process.env`. In production, the exact same variable names are set directly in Render's Environment tab (and Vercel's equivalent for frontend env vars) — the code never changes, only where the values are sourced from. This is directly tied to the real incident in Section 8: the Razorpay keys existed in my local `.env` but were never added to Render, so the moment the Razorpay SDK ran its constructor at import time, it threw immediately in production while working fine locally — a very concrete lesson in why "works on my machine" isn't the same as "configured in production."

**Q: What is MongoDB Atlas? Why use a managed DB service?**
Atlas is MongoDB's official managed cloud database — it handles provisioning, replication, backups, and scaling infrastructure for you, instead of self-hosting and maintaining a MongoDB server yourself. For a solo/small-team project like PEARL, self-managing replication and backups would be pure overhead with no benefit; Atlas's free tier gives production-grade reliability (a replicated cluster) without any of that operational burden.

**Q: How does your frontend know the backend URL in production vs local dev?**
An environment variable (e.g., `VITE_API_URL`) baked in at build time by Vite — pointing at `http://localhost:5000` locally and the real Render URL in the Vercel production build. The Axios instance reads this once to set its `baseURL`, so no code path has a hardcoded URL that would need manual swapping per environment.

**Q: Have you used Docker?**
Not in PEARL directly — I deployed straight to Vercel/Render's native build pipelines rather than containerizing. I understand the concept (packaging the app + its exact runtime environment into a portable image so "works on my machine" becomes "works everywhere identically") and it's directly relevant to the real bug I hit — an un-pinned Express version pulling a breaking major upgrade on a fresh `npm install` is *exactly* the class of problem a locked-down Docker image (or at minimum a committed lockfile with strict versioning) would have prevented. I'd say that honestly rather than overclaim Docker experience I don't have.

---

## SECTION 7 — MERN "Connect the Dots"

**Q: Walk me through your app's full request flow.**
User clicks something in React (e.g., "Add to Bag" or submits checkout) → the relevant `api/*.js` Axios wrapper fires an HTTP request, with the interceptor auto-attaching the JWT if the user's logged in → Express receives it, runs it through mounted middleware (CORS, JSON body parsing, then `auth.js` if it's a protected route) → the matching router's handler runs → for anything touching the DB, it calls Mongoose, which translates to a MongoDB query/write → the response flows back up through Express → Axios resolves the promise in React → the component's state updates (`setState`/`useState`) → React re-renders only the parts of the DOM that actually changed (virtual DOM diff). For the two "instant" interactions (cart, wishlist), that whole backend hop is deliberately skipped — it's read-modify-write straight to `localStorage`, then a `CustomEvent` notifies any other mounted component that cares.

**Q: How do frontend and backend communicate during local development (CORS, proxy)?**
Locally, the Vite dev server and the Express server run on different ports, which makes every API call cross-origin from the browser's perspective — so the backend's explicit CORS origin whitelist has to include the local dev URL, or every request gets blocked before it even reaches a route handler. An alternative some projects use instead is a `proxy` entry in the dev server config that makes requests *look* same-origin during development (sidestepping CORS locally), while the CORS config still has to be correct for the real production domains regardless. PEARL uses the explicit whitelist approach on the backend rather than a dev proxy.

**Q: If a user submits a form, where does validation happen — React, Express, or both? Why both?**
Both, and they serve different purposes. React-side validation is for *user experience* — instant feedback without a network round trip, e.g., catching an empty password field before even hitting submit. Express/Mongoose-side validation is for *security and data integrity* — because frontend validation can always be bypassed (a user could call the API directly with curl, skipping the React form entirely), so the backend has to independently enforce the same rules or worse data can slip into the database. In PEARL, Mongoose's schema validation (`required`, `unique`) is the real enforcement layer; anything in the React forms is purely for a smoother UX on top of that, never a substitute for it.

**Q: How would you handle a slow API call in your React app?**
Explicit `loading` state rendered as a spinner/skeleton while the request is in flight (which `CategoryPage.jsx` already does), an `error` state with a retry option if it fails or times out, and for a genuinely bad-connection scenario, an Axios request timeout so the UI doesn't just hang indefinitely waiting on a request that may never resolve. A React error boundary is a slightly different tool — it catches *rendering* errors (a component throwing during render), not network failures, so it's a complementary safety net rather than the fix for a slow API call specifically.

**Q: How is your MongoDB schema structured for [a specific feature]? Why?**
Best concrete example: **Order**. It embeds a price snapshot per line item (`{ product, quantity, price }`) instead of only holding a live reference to the Product. The reasoning is correctness, not performance: if a product's price changes after someone's already bought it, that historical order's total must stay exactly what was actually paid — referencing the live product would mean an old order's displayed total silently drifts every time the product's price changes, which is a real financial-reporting bug waiting to happen. So `Order` is a case where I deliberately chose embedding over referencing even though Product already exists as its own collection.

---

## SECTION 8 — Project Deep-Dive

**Q: Explain your project's full architecture (frontend, backend, DB, auth flow).**
React (Vite) frontend, deployed on Vercel, talking to a Node/Express REST API on Render over `/api/auth`, `/api/products`, `/api/cart`, `/api/orders`, `/api/ai`, backed by MongoDB Atlas via Mongoose. Auth is stateless JWT + bcrypt (Section 5). Two third-party integrations: Razorpay for payments (two-step create-order/verify-signature flow) and Google Gemini 2.5 Flash Lite for the AI stylist, grounded against real inventory pulled from MongoDB before every prompt. Cart/wishlist intentionally live client-side in `localStorage` rather than round-tripping to the backend for every interaction, communicated across components via native browser `CustomEvent`s instead of a state-management library.

**Q: Show me your MongoDB schema — why did you design the relationships this way?**
`User` — bcrypt-hashed password only; `wishlist` is an array of Product ObjectId refs (kept live/current, not a snapshot, since a wishlist should reflect today's price/stock). `Product` — includes a `tags: [String]` field that exists *specifically* to feed the AI stylist's prompt with extra matchable context, which is a schema decision driven directly by a feature requirement, not just "generic product fields." `Order` — embeds a price snapshot per line item rather than only referencing Product, for the correctness reason covered above (historical totals must never drift).

**Q: What was the trickiest bug involving the MERN stack specifically?**
The full production incident (worth walking through in detail — see below), which is really *two* stacked bugs, both classic MERN-stack gotchas: (1) an un-pinned Express version auto-upgrading to a major release whose routing library rejected a bare `'*'` wildcard pattern I had in my CORS setup, crashing the server on boot; and (2) once that was fixed, a second, previously-hidden crash — the Razorpay SDK being constructed at *module import time* in `routes/orders.js`, before any request ever arrived, with a missing production env var taking down the *entire* Node process, not just the payment routes, because Express mounts all routers in the same process. I traced it methodically: confirmed the request URL was hitting the right backend, hit the health-check route to prove the process was alive at all, discovered I'd actually been checking a *stale, deleted* Render service the whole time (two similarly-named services in the dashboard), found the real active service was silently still serving a three-month-old failed deploy — which is *why* the health route worked while nothing else did — forced a fresh deploy to get real current logs, and only then found both root causes in sequence.
**The lesson I actually took from it:** pin exact dependency versions in production, and never let a third-party SDK's constructor run at import time for a feature that isn't even being called yet — that one coupling meant an *unrelated* feature (checkout) could silently take down login and product browsing, because they all share one Node process.

**Q: If your app needed to scale to 10x users, what would break first, and what would you do?**
Honestly ranked, in the order I'd expect them to hit:
1. **Single Render instance, single process** — no clustering/horizontal scaling currently. Fix: multiple instances behind a load balancer, or Node's `cluster` module to use more than one core.
2. **No rate limiting** — `/api/ai/style-me` calls a paid external API (Gemini) per request with zero throttling; at 10x traffic that's both a cost risk and an abuse vector. Fix: `express-rate-limit`, especially on that route and on login.
3. **Unindexed product search** — the `?search=` query filter is a regex scan today, fine at a small catalog size, not fine at 10x product count and 10x concurrent searches. Fix: a text index, or move to a dedicated search service (Atlas Search/Elasticsearch) if the catalog gets large.
4. **The two-parallel-cart-systems gap** (Section 7.1 of my own known-issues list) — cart/wishlist only living in `localStorage` means it doesn't sync across a user's devices, which becomes a much more visible gap as the user base — and expectations — grow. Fix: finish wiring `ProductCard.jsx` to the already-half-built backend cart/wishlist routes.
I'd rather name these proactively than wait to be asked "what's broken" — it shows I know my own system's real limits, not just its happy path.

**Q: Did you write any tests (Jest, React Testing Library, Supertest)?**
Honestly, no automated test suite currently — which I'd rather say directly than dodge. If I added tests, I'd prioritize Supertest for the backend's two highest-stakes flows first (the Razorpay signature-verification endpoint, since a broken verification silently means "anyone gets a free order," and the auth routes), then Jest/RTL for the frontend components with the most non-trivial logic (the cart read-modify-write functions, and `AIStylist.jsx`'s mode state machine), rather than chasing high coverage numbers on simple presentational components with no real logic to break.

---

## Section 9 — The 30-Second Pitch (for warm-up / "tell me about your project")
> "PEARL is a full-stack luxury fashion e-commerce platform — customers browse men's and women's clothing by category, save items to a wishlist, add to cart, and check out with real payment processing through Razorpay. The standout feature is an AI Stylist powered by Google's Gemini model that gives personalized outfit recommendations from either a style quiz, an uploaded photo, or a one-click quick pick — and it's grounded entirely in the store's real inventory, so it never recommends something that doesn't actually exist in the catalog. Frontend's React with Vite, backend is Node/Express with MongoDB and JWT auth, deployed on Vercel and Render."

**Non-technical version:** "It's an online clothing store where an AI stylist looks at your photo or asks a few questions and tells you exactly what to buy from the collection — then you can pay for it right there."

---

## SECTION 10 — APIs & REST

**Q: What is REST? What makes an API RESTful?**
REST (Representational State Transfer) is an architectural style for designing APIs around resources — nouns, not actions — manipulated through a small, standard set of HTTP verbs. What makes an API actually RESTful in practice: each resource has its own URL (`/products`, `/orders/:id`), the right HTTP method expresses the intent (GET to read, POST to create...), the server is stateless (Section on statelessness below), and responses use standard HTTP status codes to communicate outcome rather than everything returning 200 with an error message buried in the body.
PEARL's API follows this: `/api/products`, `/api/orders`, `/api/cart` are resources; GET/POST/PATCH map to read/create/update on them, and I don't have one giant `/api/doStuff` endpoint that takes an "action" parameter, which is the kind of thing that quietly turns an API un-RESTful.

**Q: Explain HTTP methods — difference between PUT and PATCH.**
- **GET** — read, no side effects, no body.
- **POST** — create a new resource (PEARL: `POST /api/auth/signup`, `POST /api/orders/create-razorpay-order`).
- **PUT** — replace a resource *entirely* with what you send; if you omit a field, it's typically wiped/reset.
- **PATCH** — update *part* of a resource; only the fields you send are changed, the rest stay as-is.
- **DELETE** — remove a resource.
The PUT vs PATCH distinction in one line: PUT says "here is the whole new object," PATCH says "here's what changed." If PEARL had a "update shipping address" endpoint, that should be PATCH — you don't want the client forced to resend the entire user object just to change one field.

**Q: Common HTTP status codes and what they mean.**
- **200 OK** — success, generic.
- **201 Created** — success, and a new resource was created (PEARL returns this on successful signup/order creation).
- **400 Bad Request** — the client sent malformed/invalid data (e.g., a Mongoose validation failure in PEARL bubbling up as a 400).
- **401 Unauthorized** — not authenticated at all (missing/invalid JWT — what PEARL's `auth.js` middleware returns).
- **403 Forbidden** — authenticated, but not allowed to do this specific thing (this is exactly the gap in PEARL's known issues — `POST /api/products` only checks 401-level "is this a valid token," not a 403-level "is this user an admin").
- **404 Not Found** — resource doesn't exist at that URL/ID.
- **500 Internal Server Error** — the server itself broke while handling the request (unhandled exception).
- **502 Bad Gateway** — a server acting as a proxy/gateway got an invalid response from the upstream server it was forwarding to — commonly what you'd see if, say, Render's edge got a response from a crashed backend process, which is close to what the real PEARL production incident would have surfaced as at the infrastructure layer.

**Q: What is idempotency? Which HTTP methods are idempotent?**
An operation is idempotent if calling it once vs calling it many times with the same input leaves the system in the same state — no extra side effects from repeating it. GET, PUT, DELETE are idempotent (deleting an already-deleted resource, or PUT-ing the same full object twice, ends in the same state either way). POST is *not* idempotent — calling it twice typically creates two resources. This is exactly why PEARL's Razorpay verification has to be careful: if a client retries `verify-payment` after a network hiccup, that request needs to behave idempotently in effect — the second call shouldn't create a second paid order — even though POST itself has no built-in idempotency guarantee. That's a real thing I'd flag as needing an explicit "already verified, no-op" check.

**Q: Difference between REST and GraphQL?**
REST exposes multiple fixed endpoints, each returning a fixed shape of data — if you need data from three resources, that's often three requests, and you sometimes over-fetch fields you don't need. GraphQL exposes a single endpoint where the client specifies exactly what fields it wants across related resources in one query, avoiding both over-fetching and the multiple-round-trips problem. Tradeoff: REST is simpler to build, cache (HTTP caching works naturally per URL), and reason about; GraphQL adds real power for complex, deeply-nested data needs at the cost of more setup complexity and harder HTTP-level caching. PEARL's data needs are simple enough (a handful of clear resources) that REST was the right call — GraphQL would be solving a problem PEARL doesn't have.

**Q: What is API versioning and why is it needed?**
Prefixing/labeling your API by version (`/api/v1/products`) so you can change or break the API's shape for new clients without instantly breaking every existing client still calling the old version. It matters once you have consumers you don't fully control (a mobile app already shipped to app stores, a third party integration) — you can't force them all to update the instant you change a field. PEARL doesn't version its API currently (`/api/products`, no `/v1/`), which is fine for a single first-party frontend I fully control and deploy in lockstep with the backend — but it's a real gap I'd address before ever exposing this API to external/third-party consumers.

**Q: What is pagination? Offset-based vs cursor-based?**
Returning results in smaller pages instead of the entire dataset in one response — necessary once a collection is large enough that returning it all is slow and wasteful. **Offset-based** (`?page=2&limit=20`, or `skip`/`limit`) is simple to implement but gets inconsistent under concurrent writes (if an item's inserted while you're paging, you can see duplicates or skip an item) and gets slower on large offsets since the DB still has to scan past all the skipped documents. **Cursor-based** (`?after=<lastId>`) uses a stable reference point (usually the last item's ID/timestamp) instead of a raw numeric offset — more consistent under concurrent changes, and doesn't degrade the same way at scale. PEARL's product listing doesn't paginate currently — it returns full filtered result sets, which is fine at today's small catalog size but is exactly the kind of thing that'd need offset (or cursor, if the catalog gets genuinely large) pagination added before scaling up.

**Q: Difference between PATCH and PUT for partial updates?**
(Same core answer as above, phrased for "partial updates" specifically:) PATCH is *designed* for partial updates — send only the changed fields, server merges them into the existing resource. PUT technically implies a full replace, so using PUT for a "partial" update is a misuse of the verb's contract — a client PUT-ing just `{ email: "new@x.com" }` could, depending on server implementation, wipe out every other field not included. If it's a partial update, PATCH is the semantically correct choice.

**Q: What is a stateless API? Why does REST emphasize statelessness?**
Stateless means the server keeps no memory of previous requests between calls — every request must carry everything needed to understand and authorize it on its own (PEARL: the JWT itself, sent fresh on every request, carries the user's identity — the server doesn't keep a session object remembering "this connection is logged in as X"). This matters for scaling: if the server held session state in memory, you couldn't freely load-balance requests across multiple server instances (a user's second request might hit a different instance that never saw their login). Statelessness is exactly what lets PEARL's backend, in principle, run as multiple horizontally-scaled instances (Section 8's "what breaks at 10x users" answer) without needing sticky sessions or a shared session store.

---

## SECTION 11 — Authentication & Security

**Q: Difference between authentication and authorization?**
Authentication is "who are you" (PEARL: verifying the JWT proves the request really is from a specific logged-in user). Authorization is "what are you allowed to do" (does *this* user have permission for *this* action). PEARL's known gap (Section 7.2 of the project doc) is a textbook example of conflating the two: `POST /api/products` checks authentication (valid JWT = you're some logged-in user) but not authorization (are you an *admin*?) — so any registered customer can currently create products. That's precisely why the two concepts need to be handled as separate checks, not one.

**Q: How does JWT work? What's stored in a JWT?**
A JWT has three base64-encoded parts separated by dots: a header (algorithm/type), a payload (claims — in PEARL, just `{ id: user._id }` plus standard fields like expiry), and a signature (an HMAC of the header+payload signed with the server's secret). The server issues it on login; the client sends it back on every request; the server re-verifies the signature using the same secret to confirm the payload hasn't been tampered with. Crucially, the payload is only base64-*encoded*, not encrypted — anyone can decode and read it (never put a password or sensitive secret in a JWT payload) — the signature is what prevents *forging or altering* it undetected, not what hides its contents.

**Q: Difference between session-based auth and token-based auth?**
Session-based: server creates a session on login, stores it server-side (in memory or a store like Redis), and gives the client a session ID (usually in a cookie); every request, the server looks up that ID to know who's logged in — stateful. Token-based (JWT): the server signs a self-contained token and the client presents it every request; the server just verifies the signature, no server-side lookup or storage needed — stateless. PEARL uses token-based specifically *because* it avoids needing a session store, which fits a simple two-service deployment (Vercel + Render) with no shared session infrastructure between instances.

**Q: What is OAuth?**
A standard protocol that lets a user grant a third-party app limited access to their data on another service (e.g., "Sign in with Google") without ever handing that app their actual Google password — the app gets a scoped access token instead, issued after the user approves the request on the actual provider's site. PEARL doesn't implement OAuth (its auth is email/password + JWT only) — if I added "Sign in with Google," that's exactly the pattern I'd reach for, since it also removes the burden of PEARL ever having to store/hash a password for those users at all.

**Q: What is CORS and why does it exist?**
(Also in Section 2, restated for security framing:) CORS exists as a browser-enforced security boundary — without it, any malicious website could silently make authenticated requests to, say, your bank's API using cookies your browser already holds for that bank, and read the response. The browser blocks cross-origin responses by default unless the target server explicitly opts in via CORS headers, saying "requests from this origin are allowed." PEARL's backend opts in with an explicit whitelist (not a wildcard) specifically because `credentials: true` is set — pairing a wildcard origin with credentials is something browsers refuse outright, since that combination would defeat the whole point of the protection.

**Q: What is SQL injection and how do you prevent it?**
Injecting malicious SQL through unsanitized user input concatenated directly into a query string, so the input is executed *as code* rather than treated as data — e.g., a login form field containing `' OR '1'='1` tricking a naive query into returning true for any password. Prevention: parameterized queries / prepared statements (the driver keeps query structure and user data strictly separate), or an ORM that does this for you by default. PEARL uses MongoDB, not SQL, so classic SQL injection doesn't directly apply — but the equivalent risk (**NoSQL injection**) is real: if a route naively did `User.find({ email: req.body.email })` and `req.body.email` could be an *object* like `{ $ne: null }` instead of a string, Mongo would interpret that as an operator, not a literal value, potentially bypassing an intended filter. Mongoose's schema typing helps here by coercing/validating expected types, but it's worth naming as the NoSQL-flavored version of the same underlying class of bug.

**Q: What is XSS and CSRF? How are they different?**
**XSS (Cross-Site Scripting):** an attacker gets malicious JavaScript to run *in your site's own page*, in your users' browsers — usually by injecting it through unsanitized user input that later gets rendered as raw HTML/JS. Once it runs, it has access to anything the page's JS has access to, including reading `localStorage` — which is exactly why PEARL storing its JWT in `localStorage` (Section 5) is only safe *as long as* PEARL has no XSS hole; React does help by default here since it escapes rendered content rather than injecting raw HTML, unless you explicitly opt out with `dangerouslySetInnerHTML`.
**CSRF (Cross-Site Request Forgery):** tricks a user's *browser* into making an unwanted authenticated request to a site they're already logged into (via cookies) — from a completely different, malicious site, exploiting the fact that cookies are sent automatically. The core difference: XSS runs attacker code *inside your site*; CSRF forges a request *from a different site*, riding on the browser's existing cookie-based session. PEARL is naturally somewhat less exposed to CSRF specifically because its auth token is manually attached as an `Authorization` header (via the Axios interceptor) rather than an auto-sent cookie — a forged cross-site request has no way to attach that header on the victim's behalf. CSRF becomes a real concern the moment auth moves to cookies, which ties directly back to the localStorage-vs-cookie tradeoff discussion in Section 5.

**Q: Hashing vs encryption? Why hash passwords instead of encrypting them?**
Encryption is reversible — anyone holding the right key can decrypt it back to the original. Hashing is one-way by design — there's no key that turns a hash back into the original input; you can only ever *compare* a new input's hash against the stored one. Passwords should never be recoverable by anyone, including you (the app owner) — you only ever need to *verify* a login attempt matches, never *read back* someone's actual password — so a one-way hash is the correct primitive, and reversible encryption would be a strictly worse (and more dangerous) choice, since a compromised encryption key would expose every user's real password at once.

**Q: What is salting in password hashing?**
A random value added to each password before hashing, unique per user, stored alongside the hash. Without salting, two users with the identical password would produce the identical hash — and it opens the door to rainbow-table attacks (precomputed hash lookup tables for common passwords). With a unique salt per user, the same password hashes to a completely different result for every user, so a precomputed table becomes useless and each hash has to be attacked individually. `bcrypt.hash(password, saltRounds)` — which PEARL uses — automatically generates and embeds a unique salt per call; I don't manage salts manually.

---

## SECTION 12 — System Design Basics

**Q: How would you design a simple URL shortener?**
Core idea: a `short_code → long_url` mapping, stored in a fast key-value-ish store. On `POST /shorten`, generate a short unique code (either a counter converted to base62, or a random string with a collision check) and save `{ code, longUrl, createdAt }`. On `GET /:code`, look up the code and issue a `301`/`302` redirect to the stored long URL. Key design considerations I'd raise proactively: use a redirect status code, not a JSON response, so browsers actually navigate; consider whether short codes should expire or be permanent; and since reads (redirect lookups) vastly outnumber writes (creating a new short link), that read path is the one worth caching aggressively (see caching, next question) — a classic read-heavy system design pattern.

**Q: What is caching? Where would you add a cache in a simple web app?**
Storing a copy of expensive-to-compute or expensive-to-fetch data somewhere faster to access, so repeated requests for the same thing don't redo the full work every time. In PEARL, the clearest caching opportunity is the product catalog — it changes relatively rarely compared to how often it's read, so a short-TTL cache (in-memory, or Redis if running multiple server instances) in front of `GET /api/products` would cut a lot of redundant identical DB queries. The AI Stylist route is a *more valuable* caching target in some ways — if two users hit "quick pick" with the same input, caching the Gemini response briefly would save real API cost, not just latency, since every uncached call is a paid external API request.

**Q: What is a load balancer? Why is it needed?**
A component that sits in front of multiple server instances and distributes incoming requests across them — by round robin, least-connections, or other strategies — so no single instance is overwhelmed while others sit idle, and so traffic keeps flowing even if one instance goes down. It's the piece that makes horizontal scaling (Section 8's "10x users" answer) actually work in practice — without it, running multiple copies of PEARL's backend wouldn't help, since there'd be no way to spread requests across them.

**Q: Horizontal vs vertical scaling?**
Vertical scaling = making one machine bigger (more CPU/RAM on the same box). Horizontal scaling = adding *more* machines and spreading load across them (needs a load balancer). Vertical is simpler — no architecture change needed — but has a hard ceiling (there's a biggest machine you can rent) and a single point of failure. Horizontal has effectively no ceiling and survives individual machine failures, but requires the app to be stateless (Section 10) to work correctly, which is exactly why PEARL's stateless JWT-based auth is a prerequisite that's already in place if I ever needed to scale horizontally.

**Q: What is a CDN and why is it used?**
A Content Delivery Network — a geographically distributed network of servers that cache and serve static assets (JS/CSS bundles, images) from a location physically close to the requesting user, instead of every request traveling back to one origin server. Reduces latency and offloads traffic from the origin. PEARL's frontend, deployed on Vercel, gets this essentially for free — Vercel serves the built static assets through its own CDN automatically, which is one of the concrete reasons I picked it over something like plain EC2 hosting for the frontend.

**Q: What is a message queue? Give an example use case.**
A component that lets one part of a system hand off work to another *asynchronously* — the producer pushes a message onto the queue and moves on immediately, instead of blocking until the work is done; a separate consumer process picks messages off the queue and does the actual work in the background. Classic example: sending a confirmation email after signup — you don't want the signup HTTP request to hang while an email provider's API responds, so you'd push an "send welcome email" message onto a queue and let a background worker handle it, keeping signup itself fast. PEARL doesn't use a message queue currently — every operation (including the Gemini AI call) runs synchronously within the request/response cycle — which is a real, honest limitation: if I added anything slow-and-non-critical-to-the-immediate-response (order confirmation emails, for instance), a queue is exactly what I'd introduce rather than making the user's request wait on it.

**Q: Synchronous vs asynchronous processing?**
Synchronous: the caller waits for the operation to fully complete before moving on (PEARL's `verify-payment` endpoint, for example — the client genuinely needs to know the result before proceeding, so it should stay synchronous). Asynchronous: the operation is kicked off and the caller continues immediately, getting notified or checking back later for the result — appropriate exactly for work the immediate response doesn't actually depend on (an email, a log write, an analytics event).

**Q: Monolith vs microservices — pros/cons, and which for a small project?**
Monolith: one deployable application containing all functionality — simpler to develop, test, and deploy for a small team, but a bug or resource spike in one part can affect the whole app (which is *literally* what happened in PEARL's real production incident — a payment SDK crash took down completely unrelated routes like login and browsing, because they're all one process). Microservices: functionality split into independently deployable services — isolates failures and allows scaling/deploying pieces independently, at the cost of real operational complexity (network calls between services, distributed data consistency, more infrastructure to manage). For a project PEARL's size, a monolith was the right call — the team is effectively one person, the traffic doesn't demand independent scaling of different features, and microservices would add coordination overhead with no corresponding benefit yet. That said, the production incident is a genuinely good illustration of monolith's real downside, and I'd bring that up unprompted if asked to justify the choice — it shows I'm not picking "monolith" just because it's simpler to say.

---

## SECTION 13 — Backend Framework Specific (Node/Express, as used in PEARL)

*(Middleware, routing, global error handling, env vars, and async/await are already covered in depth in Sections 2 and 3 above — summarized here for completeness, plus the two new topics: ORMs and connection pooling.)*

**Q: What is an ORM? Pros and cons?**
A layer that lets you interact with a database using your programming language's objects/methods instead of writing raw query language by hand — Mongoose is technically an *ODM* (Object-Document Mapper, the Mongo-flavored equivalent) rather than a strict SQL ORM, but the concept's the same. **Pros:** schema validation in one place, less repetitive boilerplate, easier to reason about relationships in code. **Cons:** an abstraction layer can hide what's actually happening at the database level, generated queries aren't always as optimized as hand-written ones, and there's a learning curve to the ORM's own API on top of the underlying database's. I chose Mongoose specifically for the validation/hooks value (Section 1) — for a project this size, the abstraction cost is worth it; I'd reconsider for a system with extremely performance-critical, hand-tuned queries.

**Q: What is a connection pool and why is it needed?**
Instead of opening a brand-new database connection for every single request (slow — TCP handshake + auth overhead every time) and closing it after, a connection pool keeps a set of already-open connections ready to be reused across requests. Mongoose maintains this automatically under the hood when you call `mongoose.connect()` once at server startup — which is exactly what PEARL's `server.js` does: connect once when the process boots, not per-request — so every route handler that queries the DB is borrowing an already-warm connection from that pool rather than paying connection setup cost on every single API call.

---

## SECTION 14 — Networking Basics

**Q: What happens when you type a URL and hit enter?**
End-to-end, at a level I'd actually walk through out loud:
1. **DNS resolution** — the browser needs the IP address behind the domain name; it checks its own cache, then the OS's, then queries a DNS resolver (often the ISP's or a public one like 8.8.8.8), which walks the DNS hierarchy (root → TLD → authoritative nameserver) until it gets back an IP.
2. **TCP handshake** — the browser opens a TCP connection to that IP on the target port (443 for HTTPS) via the three-way SYN / SYN-ACK / ACK handshake.
3. **TLS handshake** (if HTTPS) — client and server negotiate encryption, exchange certificates, and establish a secure channel before any actual HTTP data is sent.
4. **HTTP request** — the browser sends the actual request (method, path, headers, cookies).
5. **Server processing** — for PEARL specifically, this is the whole Express pipeline: CORS/body-parsing middleware → auth middleware if protected → route handler → Mongoose query to MongoDB → response assembled.
6. **Response sent back**, browser receives it.
7. **Rendering** — for an HTML page, the browser parses HTML, builds the DOM, fetches linked resources (CSS/JS/images — this is where a CDN, if used, serves those), builds the render tree, and paints the page; for a React SPA like PEARL's frontend specifically, the initial HTML is minimal and then React's own JS takes over rendering the actual UI client-side, and subsequent navigation (via React Router) doesn't repeat steps 1–6 at all — that's the entire point of client-side routing (Section 4).

**Q: TCP vs UDP?**
TCP is connection-oriented and reliable — it guarantees delivery, order, and retransmits lost packets, at the cost of more overhead (handshake, acknowledgments). UDP is connectionless and "fire and forget" — faster, lower overhead, but no delivery guarantee. HTTP (and therefore every PEARL API call) runs over TCP because correctness matters more than raw speed for that traffic — losing or reordering part of a payment-verification request would be a real problem. UDP is the right choice instead for things like live video/voice calls, where a dropped packet is preferable to the delay of waiting for a retransmission.

**Q: What is DNS?**
The system that translates human-readable domain names (`pearl-brand.vercel.app`) into the IP addresses machines actually route traffic to — effectively the internet's phone book, structured as a hierarchy (root servers → top-level-domain servers → authoritative servers for the specific domain) rather than one giant flat lookup table, so it can scale globally.

**Q: HTTP vs HTTPS?**
HTTPS is HTTP layered on top of TLS encryption — the request/response content is encrypted in transit, and the server's identity is verified via a certificate, whereas plain HTTP sends everything (including, critically, auth headers/cookies) as readable plaintext over the network. PEARL's JWT is sent as an `Authorization` header on every request — if that traveled over plain HTTP, anyone on the same network path could read the token straight off the wire and impersonate the user; HTTPS is what makes bearer-token auth actually safe to use at all, which both Vercel and Render provide by default.

**Q: What is a port? Common ports?**
A numbered endpoint on a machine that lets multiple network services run on the same IP address without colliding — the IP gets you to the right machine, the port gets you to the right *service* on it. Common ones: **80** (HTTP), **443** (HTTPS), **3000** (a very common default for Node dev servers — what PEARL's local Express server typically runs on), **5432** (PostgreSQL's default — not directly relevant to PEARL since it's Mongo, but worth knowing), and MongoDB's own default is **27017**.

---

## SECTION 15 — Git / Version Control

**Q: `git merge` vs `git rebase`?**
`merge` combines two branches' histories by creating a new "merge commit" that has both branches as parents — the full history of both branches is preserved exactly as it happened, including all the messy intermediate commits. `rebase` instead replays your branch's commits one by one *on top of* the target branch, producing a clean, linear history with no merge commit — but it rewrites commit hashes, which is genuinely dangerous on a branch anyone else has already pulled (their history and yours will diverge and conflict). Rule I follow: rebase freely on my own local feature branches before pushing/opening a PR (to keep history clean), but never rebase a branch that's already shared/pushed and being worked on by others — merge for that.

**Q: What is a merge conflict and how do you resolve it?**
Git can auto-merge changes when two branches touched *different* parts of a file, but when both branches changed the *same* lines, it can't decide which version is "correct" — that's a merge conflict, and Git marks the file with `<<<<<<<` / `=======` / `>>>>>>>` conflict markers showing both versions. Resolving it means manually opening the file, deciding which change(s) to keep (sometimes both, combined), removing the conflict markers, then `git add` the resolved file and complete the merge/rebase. In a solo project like PEARL, conflicts are rarer since there's only one person editing, but they'd show up if I worked on two feature branches touching the same file (e.g., `server.js`) in parallel and merged both.

**Q: `git pull` vs `git fetch`?**
`fetch` downloads the latest commits/branches from the remote into your local repo, but doesn't touch your current working branch at all — you can inspect what changed before deciding what to do. `pull` is `fetch` immediately followed by a `merge` (or `rebase`, depending on config) into your current branch — it updates your working files right away. I favor `fetch` + a manual look before merging when I want to review what changed first; `pull` is fine as a quick shortcut when I trust there's nothing surprising incoming.

**Q: What is a branch? Typical branching workflow?**
A branch is an independent line of development — a pointer to a commit that can move forward with new commits without affecting `main` until explicitly merged. Typical feature-branch workflow, and what I use on PEARL: create a branch off `main` per feature/fix (`feature/ai-stylist-photo-mode`), commit incrementally there, push it, open a PR to review the diff (even solo, this is useful — GitHub's diff view catches things a local `git status` skim doesn't), then merge into `main` once it's working, and delete the branch. Keeping `main` always in a deployable state (since it auto-deploys to Vercel/Render on push) is the actual reason this discipline matters for PEARL specifically — a half-finished commit landing directly on `main` would go live immediately.

---

## SECTION 16 — Fullstack Connective Questions

*(Several of these overlap directly with Section 7's MERN connect-the-dots — answered here in the more general REST/fullstack framing.)*

**Q: Walk me through what happens end-to-end when a user clicks "submit" on a form.**
Client: form's controlled inputs are already in React state; on submit, client-side validation runs first for instant feedback (e.g., empty-field check in `Auth.jsx`). API call: the appropriate Axios wrapper fires a request (JWT auto-attached via interceptor if needed) to the matching REST endpoint. Server: Express middleware chain runs (CORS, body parsing, auth if protected) → route handler → Mongoose validates and writes/reads from MongoDB. Response: comes back as JSON with a status code. UI update: the component's `loading` state clears, either a `success` path runs (e.g., redirect home after login, clear the cart after a paid order) or an `error` state renders a message — React re-renders only the changed parts of the DOM via the virtual DOM diff.

**Q: Where should validation happen — client, server, or both? Why?**
Both, for different reasons (expanded in Section 7): client-side is for UX (instant feedback, no round trip for an obviously-empty field), server-side is the actual security/integrity enforcement, because client-side checks can always be bypassed by anyone calling the API directly. PEARL leans on Mongoose schema validation as the real enforcement layer, with lighter frontend checks purely for responsiveness.

**Q: How do you handle loading and error states in your app?**
Explicit `loading`/`error` (and often `empty`) states held in component state, set before/after the async call, with the UI branching on each — `CategoryPage.jsx` in PEARL renders three distinct outcomes rather than assuming the request always succeeds and returns non-empty data, which is a small thing that a lot of junior implementations skip.

**Q: How does your frontend talk to your backend?**
REST calls via a centralized Axios instance (`api/axios.js`) with a fixed `baseURL` (env-var driven, differing between local dev and production) and a request interceptor that auto-attaches the JWT — every resource then has its own thin wrapper file (`api/auth.js`, `api/products.js`, etc.) calling that shared instance, rather than components making raw `fetch` calls scattered everywhere with duplicated header logic.

**Q: How do you deploy your application?**
Vercel (frontend) and Render (backend), both auto-deploying from GitHub pushes to `main` — no manual CI/CD pipeline configured beyond that, which is a fair, honest fresher-level answer rather than overclaiming a custom CI/CD setup I didn't build. If asked what I'd add: automated tests running in CI *before* a deploy is triggered, so a broken build never reaches production automatically the way the real incident's breaking dependency upgrade effectively did.

---

## SECTION 17 — Project-Specific (guaranteed questions)

**Q: Walk me through your best/most complex project.**
→ Use the 30-Second Pitch (Section 9) as the opener, then go straight into architecture (Section 8) if they want more, or straight into the production debugging story (Section 8) if they ask for "complex" specifically — that incident is the strongest evidence of real complexity handled, more than any single feature description would be.

**Q: Why did you choose this tech stack?**
→ Section 1's tech-stack-choice table, condensed: React/Vite for fast component reuse across near-identical category pages; MongoDB/Mongoose for a schema-flexible product catalog; JWT+bcrypt for stateless auth with no session-store overhead; Razorpay for India-focused payments with built-in signature verification; Gemini specifically because it's multimodal (needed one API that handles both the text-quiz and photo-upload stylist modes); Vercel/Render for zero-maintenance auto-deploy on a free tier appropriate to project size.

**Q: What was the database schema? Why did you design it that way?**
→ Section 1/7's `User`/`Product`/`Order` answer — lead with the **Order embedding** decision specifically (price snapshot to protect historical totals from later price changes), since it's the one schema decision with a genuinely interesting "why," not just "because that's how you'd normally model it."

**Q: What was the hardest bug you fixed? How did you debug it?**
→ The full two-root-cause production incident (Section 8) — walk through the *investigation process* in order (checked request URL → hit health-check route → discovered a stale/deleted Render service was the real confusion → found the actual live service was silently serving a 3-month-old failed deploy → forced a fresh deploy for real logs → found root cause #1, fixed it, immediately hit root cause #2 → fixed that). The process matters as much as the fixes — it's evidence of systematic elimination over guessing.

**Q: If you had more time, what would you improve?**
→ Pull directly from the honest roadmap (Section 7 of the project doc) plus the "what breaks at 10x users" answer (Section 8): pin exact dependency versions from day one; finish wiring `ProductCard.jsx` to the already-half-built backend cart/wishlist routes instead of running two parallel systems; add a proper `role` field and real admin-authorization checks before `POST /api/products` is a genuine open door; add rate limiting, especially on the AI route and login; move toward httpOnly cookies for the JWT instead of `localStorage` given this app handles real payments; add automated tests starting with the payment-verification and auth flows.

**Q: How did you handle authentication in this project?**
→ Section 5's full answer — bcrypt hash on signup, `bcrypt.compare` + JWT (7-day expiry) on login, JWT stored in `localStorage`, Axios interceptor auto-attaches it, single `auth.js` middleware gates every protected backend route. Be ready to immediately follow with the localStorage-vs-cookie security tradeoff (Section 5) — that follow-up question is very likely to come right after this one.

**Q: Did you write tests? What kind?**
→ Section 8's honest answer: no automated suite currently; if adding, prioritize Supertest on the two highest-stakes backend flows (Razorpay signature verification, auth) before Jest/RTL on frontend logic-heavy components (cart read-modify-write functions, the AI Stylist's mode state machine) — prioritized by risk, not by chasing a coverage percentage.




------------------------------------------------------------

APIs & REST
What is REST? What makes an API RESTful?
Explain HTTP methods (GET, POST, PUT, PATCH, DELETE) — difference between PUT and PATCH.
Common HTTP status codes and what they mean (200, 201, 400, 401, 403, 404, 500, 502).
What is idempotency? Which HTTP methods are idempotent?
Difference between REST and GraphQL.
What is API versioning and why is it needed?
What is pagination? Name a couple of strategies (offset-based vs cursor-based).
Difference between PATCH and PUT for partial updates.
What is a stateless API? Why does REST emphasize statelessness?
6. Authentication & Security
Difference between authentication and authorization.
How does JWT work? What's stored in a JWT?
Difference between session-based auth and token-based auth.
What is OAuth? (High-level understanding is enough.)
What is CORS and why does it exist?
What is SQL injection and how do you prevent it?
What is XSS and CSRF? How are they different?
What is hashing vs encryption? Why do we hash passwords instead of encrypting them?
What is salting in password hashing?
7. System Design Basics (fresher-level, not deep)
How would you design a simple URL shortener?
What is caching? Where would you add a cache in a simple web app?
What is a load balancer? Why is it needed?
Difference between horizontal and vertical scaling.
What is a CDN and why is it used?
What is a message queue? Give an example use case (e.g., sending emails asynchronously).
Difference between synchronous and asynchronous processing.
Monolith vs microservices — pros/cons, and which would you pick for a small project?
8. Backend Language/Framework Specific (adapt to your stack — Node/Express, Java/Spring, Python/Django, etc.)
What is middleware? Give an example.
How does routing work in your framework?
What is dependency injection (if using Spring/NestJS)?
How do you handle errors/exceptions globally in your app?
What is an ORM? Pros and cons of using one.
How do you handle environment variables/config/secrets?
What is async/await (Node) or how does your language handle concurrency?
What is a connection pool and why is it needed for DB connections?
9. Networking Basics
What happens when you type a URL and hit enter? (Very common — be ready to explain end-to-end: DNS → TCP handshake → HTTP request → server processing → response → render.)
Difference between TCP and UDP.
What is DNS?
Difference between HTTP and HTTPS.
What is a port? What are common ports (80, 443, 3000, 5432, etc.)?
10. Git / Version Control
Difference between git merge and git rebase.
What is a merge conflict and how do you resolve it?
Difference between git pull and git fetch.
What is a branch? Explain your typical branching workflow (feature branch, PR, etc.).
11. Fullstack Connective Questions
Walk me through what happens end-to-end when a user clicks "submit" on a form (client → API → server → DB → response → UI update).
Where should validation happen — client, server, or both? Why?
How do you handle loading and error states in your app?
How does your frontend talk to your backend (REST calls, fetch/axios)?
How do you deploy your application? (Basic CI/CD awareness — even "I used Render/Vercel/Heroku" is fine at fresher level.)
12. Project-Specific (they WILL ask these — prepare hard)
Walk me through your best/most complex project.
Why did you choose this tech stack?
What was the database schema? Why did you design it that way?
What was the hardest bug you fixed? How did you debug it?
If you had more time, what would you improve?
How did you handle authentication in this project?
Did you write tests? What kind?
-----------------------------------------------
APIs & REST
Q: What is REST? What makes an API RESTful?

"REST stands for Representational State Transfer. It's an architectural style for designing APIs where we treat everything as a resource — like a user, a product, an order — and interact with those resources using standard HTTP methods.

For an API to be RESTful, it should follow a few principles:

Statelessness — each request contains all the info needed, server doesn't store client session state
Client-server separation — frontend and backend are independent
Uniform interface — resources are accessed via URLs like /users/123, and standard HTTP methods (GET, POST, PUT, DELETE) define the action
Resource-based URLs — nouns, not verbs. So /getUser is not RESTful, but GET /users/123 is.

So basically, if my API uses proper HTTP methods, meaningful resource URLs, and doesn't rely on server-side session state, I'd call it RESTful."

Q: Explain HTTP methods — difference between PUT and PATCH

"The main HTTP methods are:

GET — retrieve data, no side effects
POST — create a new resource
PUT — update/replace a resource entirely
PATCH — update a resource partially
DELETE — remove a resource

For PUT vs PATCH specifically — PUT expects the entire resource to be sent, and it replaces the whole thing. So if I PUT a user object with just { name: 'John' }, it might wipe out other fields like email or age if they're not included.

PATCH is for partial updates — I only send the fields I want to change.

javascript
// PUT - replaces entire resource
PUT /users/123
{ "name": "John", "email": "john@x.com", "age": 25 }

// PATCH - updates only specified fields
PATCH /users/123
{ "age": 26 }

So in practice, if I'm just updating one field, I'd use PATCH. If I'm replacing the whole object, I'd use PUT."

Q: Common HTTP status codes

"Status codes are grouped by their first digit:

2xx = Success — 200 OK (successful GET/PUT), 201 Created (successful POST that created a resource)
4xx = Client error — 400 Bad Request (malformed request), 401 Unauthorized (not authenticated — no or invalid token), 403 Forbidden (authenticated but not allowed to access this), 404 Not Found (resource doesn't exist)
5xx = Server error — 500 Internal Server Error (something broke on the server), 502 Bad Gateway (a server acting as a gateway/proxy got an invalid response from an upstream server)

A quick way I remember 401 vs 403 — 401 means 'I don't know who you are,' 403 means 'I know who you are, but you're not allowed here.'"

Q: What is idempotency? Which HTTP methods are idempotent?

"Idempotency means that no matter how many times you make the same request, the result is the same — it doesn't change state further on repeated calls.

GET, PUT, DELETE are idempotent. If I call DELETE /users/123 once or five times, the end result is the same — the user is deleted.
POST is NOT idempotent, because calling it multiple times typically creates multiple new resources — like submitting a form twice creates two orders.
PATCH is technically not guaranteed to be idempotent either, depending on what the update does — for example, PATCH { "age": age + 1 } would give a different result each time.

This matters in practice for things like retry logic — it's safer to auto-retry a failed PUT than a failed POST, because retrying POST might create duplicates."

Q: Difference between REST and GraphQL

"REST exposes multiple endpoints, one per resource — like /users, /posts, /comments. The problem is sometimes I over-fetch (get more data than I need) or under-fetch (need to make multiple calls to get related data).

GraphQL exposes a single endpoint, and the client specifies exactly what data it wants in the query.

graphql
query {
  user(id: 123) {
    name
    posts {
      title
    }
  }
}

So with GraphQL, I get exactly the fields I asked for, in one request, instead of hitting /users/123 and then /users/123/posts separately like I might in REST.

Trade-off: REST is simpler to set up and cache (browsers/CDNs cache GET requests naturally), GraphQL is more flexible for complex data needs but adds complexity in setup and caching."

Q: What is API versioning and why is it needed?

"API versioning means maintaining different versions of an API so that changes don't break existing clients. If I change my API's response structure and someone else's app or my own frontend is still expecting the old structure, it'll break.

Common approaches:

/api/v1/users
/api/v2/users

Or via headers: Accept: application/vnd.myapp.v2+json

I'd use versioning when I need to make a breaking change but still support users/apps on the old version during a transition period."

Q: What is pagination? Offset-based vs cursor-based

"Pagination means breaking large result sets into smaller chunks instead of returning everything at once — important for performance.

Offset-based — you specify page number and page size:

GET /products?page=2&limit=10

Simple to implement, but can have issues if data changes between requests (e.g., items shift as new ones are added, causing skipped or duplicate results).

Cursor-based — you use a pointer (usually an ID or timestamp) to fetch the next set:

GET /products?after=product_123&limit=10

This is more stable for real-time or frequently-changing data, and is what most large-scale APIs like Twitter's use, because it doesn't shift when new data is inserted.

For my project, I used [whichever you used] because [reason — e.g., simplicity for a small dataset, or stability for a feed]."

Q: What is a stateless API? Why does REST emphasize statelessness?

"Stateless means the server doesn't store any information about the client between requests. Every request must carry all the information needed to process it — like the auth token.

REST emphasizes this because it makes the system:

Scalable — any server in a load-balanced setup can handle any request, since no server needs to 'remember' the client
Simpler — no session management/synchronization needed across servers
Reliable — no risk of a server crash losing session state

This is exactly why we use JWT tokens in REST APIs instead of server-side sessions — the token itself carries the user's identity/auth info with every request, so the server doesn't need to store anything."

6. Authentication & Security
Q: Difference between authentication and authorization

"Authentication is verifying who you are — like logging in with email/password. Authorization is verifying what you're allowed to do once you're identified — like whether a regular user can access an admin dashboard.

Quick way to remember: authentication comes first (login), authorization comes after (permissions)."

Q: How does JWT work? What's stored in a JWT?

"JWT stands for JSON Web Token. It has three parts, separated by dots: header.payload.signature.

Header — algorithm used (like HS256)
Payload — the actual data/claims, like user ID, role, expiry time
Signature — created by signing the header+payload with a secret key on the server, so the token can't be tampered with

Flow: when a user logs in, server verifies credentials, creates a JWT signed with a secret, and sends it to the client. Client stores it and sends it in the Authorization header on future requests:

Authorization: Bearer <token>

Server verifies the signature on each request to confirm the token is valid and unmodified — without needing to query the database or store session state. That's what makes JWT auth stateless."

Q: Session-based vs token-based auth

"In session-based auth, after login the server creates a session and stores it (often in memory or a DB), and sends the client a session ID via a cookie. On every request, the server looks up that session ID to identify the user. This means the server has to store state.

In token-based auth (like JWT), the server issues a signed token containing the user's info. The client sends this token on every request, and the server just verifies the signature — no session storage needed.

Token-based is more scalable for distributed systems since there's no shared session store needed across servers, which is why it's common in modern REST APIs."

Q: What is OAuth?

"OAuth is an authorization framework that lets a user grant a third-party app limited access to their data on another service, without sharing their password. Classic example — 'Sign in with Google' or 'Login with GitHub.'

At a high level: the user is redirected to the provider (like Google), logs in there, grants permission, and the provider gives your app a token to access specific data (like the user's email/profile) — your app never sees the user's Google password."

Q: What is CORS and why does it exist?

"CORS stands for Cross-Origin Resource Sharing. Browsers enforce something called the same-origin policy — by default, a webpage can't make requests to a different domain than the one it's served from, for security reasons.

CORS is a mechanism that lets a server explicitly allow requests from other origins, using response headers like:

Access-Control-Allow-Origin: https://myfrontend.com

In my MERN project, since my React app runs on localhost:3000 and Express on localhost:5000 during development, those are different origins, so I needed to enable CORS on the backend using the cors npm package to allow the frontend to call the API."

Q: What is SQL injection and how do you prevent it?

"SQL injection is when an attacker inserts malicious SQL code into an input field, and if the backend directly concatenates user input into a query, that malicious code gets executed.

Example of vulnerable code:

javascript
const query = `SELECT * FROM users WHERE email = '${userInput}'`;

If someone enters ' OR '1'='1, the query becomes always-true and could leak all users' data.

Prevention: use parameterized queries / prepared statements, or an ORM (like Mongoose for MongoDB, or Sequelize for SQL), which automatically escapes user input:

javascript
db.query('SELECT * FROM users WHERE email = ?', [userInput]);

Since I used MongoDB with Mongoose, this is less of a direct risk, but the equivalent — NoSQL injection — can still happen if user input is passed directly into query operators, so validating/sanitizing input is still important."

Q: What is XSS and CSRF? How are they different?

"XSS (Cross-Site Scripting) — an attacker injects malicious JavaScript into a webpage, which then runs in other users' browsers. This usually happens when user input is rendered on a page without sanitization.

javascript
// Vulnerable: rendering raw user input
<div>{userComment}</div> // if userComment = "<script>stealCookies()</script>"

React actually escapes content by default, which helps prevent this — but I'd still sanitize input on the backend too.

CSRF (Cross-Site Request Forgery) — an attacker tricks a logged-in user's browser into making an unwanted request to a site they're authenticated on, without their knowledge. For example, if I'm logged into my bank and visit a malicious site, that site could try to trigger a money-transfer request using my active session cookie.

Key difference: XSS injects malicious code that runs in the browser; CSRF tricks the browser into sending a request the user didn't intend, using their existing authentication. Using JWT in headers (instead of cookies) actually helps mitigate CSRF, since the browser doesn't auto-attach it like it does with cookies."

Q: Hashing vs encryption. Why hash passwords instead of encrypting?

"Encryption is reversible — if you have the key, you can decrypt it back to the original data. Hashing is one-way — you can't reverse a hash back to the original input.

We hash passwords instead of encrypting them because we never actually need to know the original password — we just need to verify that what the user enters matches what's stored. If we encrypted passwords, and the encryption key got leaked, all passwords would be exposed. With hashing, even if the database is leaked, the actual passwords aren't recoverable.

In my project, I used bcrypt to hash passwords before saving to MongoDB:

javascript
const hashedPassword = await bcrypt.hash(password, 10);
// on login:
const isMatch = await bcrypt.compare(enteredPassword, hashedPassword);
```"

---

### Q: What is salting in password hashing?
"A salt is random data added to a password before hashing, so that even if two users have the same password, their hashes come out different. This protects against **rainbow table attacks**, where attackers use precomputed hash tables to reverse common passwords.

The good news is bcrypt actually handles salting automatically — every time you call `bcrypt.hash()`, it generates a random salt and embeds it in the resulting hash string, so I didn't need to manage salts manually."

---

### Bonus — What is a CDN and its use?
"CDN stands for Content Delivery Network. It's a network of geographically distributed servers that cache and serve static content — like images, CSS, JS files — from a location physically closer to the user, instead of everyone hitting one origin server.

Benefits:
- **Faster load times** — content is served from a nearby edge server instead of a potentially far-away origin server
- **Reduced load on the origin server** — since cached content is served by CDN nodes
- **Better reliability** — if traffic spikes, the CDN absorbs a lot of it instead of the main server

Example: if I deploy my React app's build files, a CDN (like the one Vercel/Netlify use under the hood) will cache and serve those static files from edge locations worldwide, so a user in another country gets fast load times instead of the request traveling all the way to my server's actual location."

---

**One tip for delivery:** don't just recite these — pause naturally, and if you used something specific in your own project (bcrypt, JWT, cors package, pagination approach), say "in my project I did X" — that personal anchor is what makes fresher answers land well instead of sounding memorized.

Want me to do the same treatment for another section (System Design, Node.js, or MongoD
```
* What is middleware? Give an example.
* How does routing work in your framework?
* What is dependency injection (if using Spring/NestJS)?
* How do you handle errors/exceptions globally in your app?
* What is an ORM? Pros and cons of using one.
* How do you handle environment variables/config/secrets?
* What is async/await (Node) or how does your language handle concurrency?
* What is a connection pool and why is it needed for DB connections?,Difference between `git merge` and `git rebase`.
* What is a merge conflict and how do you resolve it?
* Difference between `git pull` and `git fetch`.
* What is a branch? Explain your typical branching workflow (feature branch, PR, etc.).Walk me through what happens end-to-end when a user clicks "submit" on a form (client → API → server → DB → response → UI update).
* Where should validation happen — client, server, or both? Why?
* How do you handle loading and error states in your app?
* How does your frontend talk to your backend (REST calls, fetch/axios)?
* How do you deploy your application? (Basic CI/CD awareness — even "I used Render/Vercel/Heroku" is fine at fresher level.) 
* ---------------------------------------
* Node.js/Express Backend Questions
Q: What is middleware? Give an example.

"Middleware is a function that sits between the incoming request and the final response — it has access to the request, response, and a next() function to pass control to the next middleware or route handler.

In Express, middleware is used for things like logging, authentication, parsing request bodies, or handling errors.

javascript
// Custom middleware example - auth check
const authMiddleware = (req, res, next) => {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) return res.status(401).json({ message: 'No token provided' });
  
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    next(); // pass control to the next handler
  } catch (err) {
    res.status(401).json({ message: 'Invalid token' });
  }
};

app.get('/profile', authMiddleware, (req, res) => {
  res.json({ user: req.user });
});

In my project, I used middleware for authentication checks, request logging, and parsing JSON bodies with express.json()."

Q: How does routing work in your framework?

"In Express, routing maps HTTP methods and URL paths to specific handler functions. I usually organize routes using express.Router() so each resource has its own file instead of dumping everything into one app.js.

javascript
// userRoutes.js
const router = express.Router();

router.get('/', getAllUsers);
router.get('/:id', getUserById);
router.post('/', createUser);
router.put('/:id', updateUser);
router.delete('/:id', deleteUser);

module.exports = router;

// app.js
app.use('/api/users', userRoutes);

This way, a request to GET /api/users/123 gets routed to getUserById, keeping routes clean and modular. I usually follow this with a controller layer to keep route files thin — routes just define the path, controllers hold the actual logic."

Q: What is dependency injection?

"Dependency injection is a design pattern where a class or function doesn't create its own dependencies — instead, they're 'injected' from outside. This makes code more testable and loosely coupled.

In plain Express/Node, we don't have built-in DI like Spring or NestJS — I typically achieve similar loose coupling manually, by passing dependencies as parameters instead of hardcoding them:

javascript
// Instead of hardcoding the dependency inside the function
function createUserService(userRepository) {
  return {
    createUser: (data) => userRepository.save(data)
  };
}

const userService = createUserService(userRepository);

If I were using NestJS, it has built-in DI using decorators — you just declare what a class needs in its constructor, and NestJS's IoC container automatically provides it:

typescript
@Injectable()
export class UserService {
  constructor(private userRepository: UserRepository) {}
}

I haven't used NestJS's DI system directly in a project yet, but I understand the concept from Express — it's about not tightly coupling a module to its dependencies."

(If you genuinely haven't used NestJS, it's fine to say that honestly like above — much better than pretending.)

Q: How do you handle errors/exceptions globally?

"In Express, I use a global error-handling middleware — a special middleware with four parameters (err, req, res, next) that Express recognizes as an error handler. I place it at the end, after all routes.

javascript
// Custom error class
class AppError extends Error {
  constructor(message, statusCode) {
    super(message);
    this.statusCode = statusCode;
  }
}

// In a controller
if (!user) {
  return next(new AppError('User not found', 404));
}

// Global error handler - must be last
app.use((err, req, res, next) => {
  const statusCode = err.statusCode || 500;
  res.status(statusCode).json({
    success: false,
    message: err.message || 'Internal Server Error'
  });
});

I also wrap async route handlers to catch promise rejections, since Express doesn't catch async errors automatically:

javascript
const asyncHandler = (fn) => (req, res, next) => {
  Promise.resolve(fn(req, res, next)).catch(next);
};

This way, every error — whether it's a validation error, a DB error, or an unexpected exception — flows through one place, so I get consistent error responses instead of scattered try/catch blocks."

Q: What is an ORM? Pros and cons.

"ORM stands for Object-Relational Mapping — it lets you interact with a database using code/objects instead of writing raw queries. In my case, since I use MongoDB, I use Mongoose, which is technically an ODM (Object-Document Mapping), but serves the same purpose.

javascript
// Without ORM - raw query
db.collection('users').find({ age: { $gt: 18 } });

// With Mongoose (ODM)
const users = await User.find({ age: { $gt: 18 } });

Pros:

Cleaner, more readable code
Built-in validation (schema definitions)
Protection against injection attacks since it handles query building
Middleware/hooks (like hashing password before save)

Cons:

Performance overhead compared to raw queries for very complex operations
Can hide what's actually happening at the database level, making debugging harder
Learning curve for the ORM's specific syntax, on top of the database itself

For my project's scale, Mongoose's benefits — schema validation, cleaner syntax, hooks — outweighed the performance overhead of raw queries."

Q: How do you handle environment variables/config/secrets?

"I use the dotenv package to load environment variables from a .env file into process.env during development.

javascript
// .env file (never committed to git)
MONGO_URI=mongodb+srv://...
JWT_SECRET=mysecretkey
PORT=5000

// server.js
require('dotenv').config();
const dbUri = process.env.MONGO_URI;

I add .env to .gitignore so secrets never get pushed to GitHub. In production, instead of a .env file, I set environment variables directly in the hosting platform's dashboard — like Render or Railway's environment variables section — so secrets stay out of the codebase entirely."

Q: What is async/await? How does Node handle concurrency?

"Node.js is single-threaded, but it handles concurrency using the event loop and non-blocking I/O. When Node hits an operation like a database call or file read, it doesn't wait around — it delegates that work (often to the OS or a thread pool via libuv) and moves on to handle other requests. When that operation finishes, a callback gets queued and eventually executed.

async/await is syntax built on top of Promises that makes asynchronous code look synchronous, which is much easier to read than nested callbacks or chained .then().

javascript
// Without async/await
function getUser(id) {
  return User.findById(id)
    .then(user => {
      return Order.find({ userId: user._id });
    })
    .then(orders => console.log(orders))
    .catch(err => console.error(err));
}

// With async/await - cleaner
async function getUser(id) {
  try {
    const user = await User.findById(id);
    const orders = await Order.find({ userId: user._id });
    console.log(orders);
  } catch (err) {
    console.error(err);
  }
}

So await pauses execution of that function until the promise resolves, but it doesn't block the rest of the application — other requests can still be handled by the event loop in the meantime."

Q: What is a connection pool and why is it needed?

"A connection pool is a set of pre-established database connections that are reused across multiple requests, instead of opening and closing a new connection every time.

Opening a DB connection is expensive — it involves a TCP handshake, authentication, etc. If I opened a new connection for every single request, it would slow things down significantly and could exhaust the database's max connection limit under load.

With connection pooling, a fixed number of connections are kept open and reused — when a request needs the DB, it borrows a connection from the pool, and returns it when done.

In Mongoose, this is handled automatically — when I call mongoose.connect(), it internally maintains a connection pool (default pool size is 5, but it's configurable):

javascript
mongoose.connect(process.env.MONGO_URI, {
  maxPoolSize: 10
});

So I don't manage it manually, but I know it's happening under the hood to keep things efficient."

Git
Q: Difference between git merge and git rebase

"Both are used to integrate changes from one branch into another, but they do it differently.

Merge creates a new 'merge commit' that combines the histories of both branches — so the full history, including all individual commits from both branches, is preserved.

Rebase takes the commits from your branch and replays them on top of the target branch, creating a linear history — as if you'd made those changes starting from the latest point on the main branch. It rewrites commit history rather than creating a merge commit.

# Merge
git checkout main
git merge feature-branch

# Rebase
git checkout feature-branch
git rebase main

I'd use merge when working on a shared branch where preserving exact history matters. I'd use rebase to keep my feature branch's history clean before merging it in, but I'd avoid rebasing commits that have already been pushed and shared with others, since it rewrites history and can cause conflicts for teammates."

Q: What is a merge conflict and how do you resolve it?

"A merge conflict happens when Git can't automatically combine changes — usually because two branches modified the same lines of the same file differently.

When it happens, Git marks the conflicting section in the file like this:

<<<<<<< HEAD
const greeting = "Hello";
=======
const greeting = "Hi";
>>>>>>> feature-branch

To resolve it, I open the file, manually decide which version to keep (or combine both), remove the conflict markers, then:

git add <filename>
git commit

In my experience, most conflicts happen on shared files like package.json or when two people edit the same component — communicating with teammates about who's touching what usually reduces how often this happens."

Q: Difference between git pull and git fetch

"git fetch downloads the latest changes from the remote repository but doesn't merge them into your local branch — it just updates your local copy of the remote's data, so you can review changes before merging.

git pull does a fetch and immediately merges those changes into your current branch — it's basically git fetch + git merge combined.

I personally prefer using fetch first to see what changed before deciding to merge, especially on important branches, but pull is fine for quick day-to-day syncing on my own feature branch."

Q: What is a branch? Explain your typical branching workflow

"A branch is an independent line of development — it lets you work on a feature or fix without affecting the main codebase until you're ready to merge.

My typical workflow:

Create a feature branch off main: git checkout -b feature/user-auth
Make changes and commit regularly with clear messages
Push the branch: git push origin feature/user-auth
Open a Pull Request (PR) on GitHub to merge into main
Get it reviewed (or self-review for solo projects), resolve any conflicts
Merge the PR, then delete the feature branch

This keeps main always in a stable, working state, and each feature/fix is isolated until it's ready. For team projects, I'd also expect a dev/staging branch in between feature branches and main, so nothing untested hits production directly."

Fullstack Connective Questions
Q: Walk me through what happens end-to-end when a user clicks "submit" on a form

"Let's say it's a signup form. Here's the full flow:

Client-side — user fills the form, React validates basic stuff (required fields, email format) using state and maybe a library like Formik/React Hook Form
API call — on submit, I call the backend using axios or fetch, sending form data as JSON in a POST request:
javascript
const handleSubmit = async (e) => {
  e.preventDefault();
  setLoading(true);
  try {
    const res = await axios.post('/api/users/signup', formData);
    setUser(res.data);
  } catch (err) {
    setError(err.response.data.message);
  } finally {
    setLoading(false);
  }
};
Server-side — Express receives the request, it passes through middleware (body parsing, maybe validation middleware)
Controller logic — checks if user already exists, hashes the password with bcrypt
Database — Mongoose saves the new user document to MongoDB
Response — server sends back a response, typically the created user (minus password) and a JWT token, with a status code like 201 Created
Client updates UI — React receives the response, updates state (e.g., stores the token, redirects to dashboard, or shows a success message). If there was an error, it displays the error message instead

Throughout this, I show a loading state while waiting, and handle errors gracefully instead of leaving the user stuck."

Q: Where should validation happen — client, server, or both?

"Both — and they serve different purposes.

Client-side validation is for user experience — instant feedback, like 'this field is required' or 'invalid email format,' without needing a round trip to the server.

Server-side validation is mandatory for security — client-side validation can be bypassed entirely (someone could disable JS or send a raw API request via Postman), so the server must never trust incoming data blindly.

javascript
// Server-side validation example (Express + express-validator or manual check)
if (!email || !email.includes('@')) {
  return res.status(400).json({ message: 'Invalid email' });
}

So client-side validation is for good UX, server-side validation is for actual data integrity and security — I always implement both, never rely on client-side alone."

Q: How do you handle loading and error states in your app?

"I use React state to track these explicitly for any async operation:

javascript
const [loading, setLoading] = useState(false);
const [error, setError] = useState(null);
const [data, setData] = useState(null);

const fetchData = async () => {
  setLoading(true);
  setError(null);
  try {
    const res = await axios.get('/api/products');
    setData(res.data);
  } catch (err) {
    setError(err.response?.data?.message || 'Something went wrong');
  } finally {
    setLoading(false);
  }
};

In the UI, I conditionally render based on these states — a spinner while loading is true, an error message if error is set, and the actual content otherwise. This way the user always knows what's happening instead of seeing a blank screen or silent failure."

Q: How does your frontend talk to your backend?

"I use axios (sometimes native fetch) to make HTTP requests from React to my Express API. I usually set up a base axios instance with the API URL so I don't repeat it everywhere:

javascript
// api.js
const api = axios.create({
  baseURL: process.env.REACT_APP_API_URL,
});

// attach token automatically to every request
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

export default api;

During local development, since frontend runs on localhost:3000 and backend on localhost:5000, I either enabled CORS on the backend or used a proxy setting in the React app's package.json to avoid CORS issues:

json
"proxy": "http://localhost:5000"
```"

---

### Q: How do you deploy your application?
"For a MERN app, I typically deploy each part separately:
- **Frontend (React)** — I build it with `npm run build` and deploy the static files to **Vercel** or **Netlify**, which also gives me a CDN for fast global delivery
- **Backend (Express)** — deployed to **Render** or **Railway**, which handles running the Node server
- **Database** — I use **MongoDB Atlas**, a managed cloud MongoDB service, so I don't have to self-host the database

I set environment variables (DB connection string, JWT secret, frontend URL for CORS) directly in each platform's dashboard rather than committing them to the repo. For the frontend to know where the backend is in production, I use an environment variable like `REACT_APP_API_URL` set to the deployed backend's URL.

I haven't set up a full CI/CD pipeline with automated testing yet, but I know most of these platforms (Render, Vercel) auto-deploy on every push to the main branch, which gives basic continuous deployment out of the box."

---

That covers all of it. Want me to do a rapid-fire mock round now — I'll ask you 5-6 of these questions cold, you answer, and I'll give you feedback on clarity and gaps?
```
MongoDB (heavy focus)
Why did you choose MongoDB over SQL for this project?
What is a document vs a collection?
Difference between embedding and referencing (denormalization vs normalization in MongoDB) — when would you use which?
What is _id and ObjectId? How is it generated?
How do you define relationships in MongoDB (one-to-one, one-to-many, many-to-many)?
What is aggregation pipeline? Name a few stages you've used ($match, $group, $lookup, $project).
What is $lookup used for? (It's basically a join in Mongo — very commonly asked.)
How do indexes work in MongoDB? How do you create one?
What is Mongoose? Why use it over the native MongoDB driver?
What are Mongoose schemas and models — difference between them?
What is schema validation in Mongoose (required, unique, custom validators)?
What are Mongoose middleware/hooks (pre/post save)? Give an example use case (e.g., hashing password before save).
Difference between findOneAndUpdate and updateOne.
What is population (.populate()) in Mongoose? What problem does it solve?
Is MongoDB ACID compliant? (Yes, since 4.0, for multi-document transactions — know this, it trips people up.)
What is sharding and replication in MongoDB (conceptually)?
Express.js (heavy focus)
What is Express and why is it used with Node?
What is middleware in Express? Difference between application-level, router-level, and error-handling middleware.
How does next() work?
How do you structure routes in a large Express app (routers, controllers)?
How do you handle errors globally in Express (error-handling middleware)?
What is express.json() / body-parser used for?
How do you validate incoming request data? (e.g., Joi, express-validator)
How do you implement authentication middleware (e.g., checking JWT on protected routes)?
How do you handle file uploads in Express (multer)?
What is CORS and how do you enable it in Express?
Difference between app.use() and app.get()/post().
How do you manage environment variables (dotenv)?
How would you rate-limit an API in Express?
Node.js (heavy focus)
Is Node.js single-threaded? Explain the event loop.
What is the difference between blocking and non-blocking code?
What are callbacks, promises, and async/await — how do they relate?
What is the event loop's phases (timers, I/O callbacks, poll, check, close)? (Deep — know at least basic version.)
What is libuv? What is it used for? (Handles async I/O — good to know exists.)
Difference between process.nextTick() and setImmediate(). (Sometimes asked, don't over-invest here as fresher.)
How does Node handle concurrency if it's single-threaded? (Event loop + worker threads for CPU-heavy tasks.)
What are streams in Node? Why are they useful (e.g., reading large files)?
What is require vs import (CommonJS vs ES modules)?
What is npm vs npx?
How do you handle uncaught exceptions/unhandled promise rejections?
What is clustering in Node (using multiple cores)?
React (frontend side, but will come up in "fullstack" framing)
Difference between props and state.
What is the virtual DOM and why does React use it?
What are hooks? Explain useState, useEffect, useContext with examples.
What is the dependency array in useEffect? What happens if you omit it vs leave it empty?
What is prop drilling? How do you avoid it (Context API, Redux)?
Controlled vs uncontrolled components.
What is React Router used for? How does client-side routing work?
How do you make an API call in React and manage loading/error states?
What is useMemo / useCallback — when would you use them?
Difference between class components and functional components.
What is the key prop and why is it important in lists?
Auth (very commonly asked in MERN interviews specifically)
How did you implement authentication in your MERN project? Walk through it end-to-end.
Where do you store the JWT on the frontend (localStorage vs cookies) — pros/cons/security implications of each?
How do you protect a route on the backend (middleware checking JWT)?
How do you protect a route on the frontend (protected route component)?
How do you handle token expiry / refresh tokens?
How do you hash passwords (bcrypt) — why not store plain text or use plain encryption?
Deployment / DevOps basics (MERN-specific)
How did you deploy your MERN app? (e.g., frontend on Vercel/Netlify, backend on Render/Railway, DB on MongoDB Atlas)
How do you manage environment variables in production vs development?
What is MongoDB Atlas? Why use a managed DB service?
How does your frontend know the backend URL in production vs local dev (env variables, proxy config)?
Have you used Docker? (Even basic awareness is a plus, not mandatory for freshers.)
MERN-specific "connect the dots" questions (very likely to be asked)
Walk me through your app's full request flow: user action in React → API call → Express route → middleware → controller → Mongoose/MongoDB → response → React state update → re-render.
How do frontend and backend communicate during local development (CORS issues, proxy in package.json)?
If a user submits a form, where does validation happen — React, Express, or both? Why both?
How would you handle a slow API call in your React app (loading spinners, error boundaries)?
How is your MongoDB schema structured for [specific feature in your project]? Why?
Project deep-dive (guaranteed questions — prep hardest here)
Explain your project's full architecture (frontend, backend, DB, auth flow).
Show me your MongoDB schema — why did you design the relationships this way (embed vs reference)?
What was the trickiest bug involving the MERN stack specifically (e.g., CORS issue, async bug, state sync issue)?
If your app needed to scale to 10x users, what would break first, and what would you do?
Did you write any tests (Jest, React Testing Library, Supertest)?
