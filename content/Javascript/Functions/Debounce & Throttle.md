What are debounce and throttle, and when should you use them?

Some events, such as `input`, `scroll`, and `resize`, can fire many times per second. Running expensive code on every one of them can make a page slow. Debounce and throttle are two [[Higher order Functions]] that limit how often a function runs. Both rely on [[Closures]] to remember state between calls.

| Technique | When it runs | Good for |
| --------- | ------------ | -------- |
| Debounce | After the calls have stopped for a set time | Search boxes, autosave, form validation |
| Throttle | At most once in each time interval | Scrolling, dragging, resizing |

## Debounce

Every new call cancels the previous timer, so the function only runs after a quiet period.

```js
function debounce(fn, delay) {
  let timerId;

  return function (...args) {
    clearTimeout(timerId);
    timerId = setTimeout(() => fn.apply(this, args), delay);
  };
}

const search = debounce((text) => console.log("Searching:", text), 300);

search("j");
search("ja");
search("java"); // Only this call runs: "Searching: java"
```

Using it with an input:

```js
const input = document.querySelector("#search");

input.addEventListener("input", (event) => search(event.target.value));
```

## Throttle

The first call runs immediately. Further calls are ignored until the interval has passed.

```js
function throttle(fn, interval) {
  let waiting = false;

  return function (...args) {
    if (waiting) return;

    fn.apply(this, args);
    waiting = true;
    setTimeout(() => (waiting = false), interval);
  };
}

const logScroll = throttle(() => console.log(window.scrollY), 200);

window.addEventListener("scroll", logScroll);
```

This simple version drops the calls made while waiting, so the final scroll position may not be logged.

## Common Mistakes

- Creating the debounced function inside the event handler. Each event then gets its own timer, so nothing is cancelled.

```js
// Wrong: a new debounced function on every event
input.addEventListener("input", (event) => {
  debounce(search, 300)(event.target.value);
});
```

- Expecting a return value. A debounced function returns `undefined`, because the original function runs later.
- Using throttle for animations. [[requestAnimationFrame() API]] is a better fit, as it syncs with the screen refresh.

Related: [[setTimeout() & setInterval()]], [[addEventListener()]]
