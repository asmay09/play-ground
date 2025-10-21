<!-- <script>
  // Simple reactive variable
  let count = 0;
  
  // Reactive declaration - automatically updates when dependencies change
  $: doubled = count * 2;
  
  // Reactive statement - runs whenever dependencies change
  $: if (count >= 10) {
    alert('Count is getting big!');
    count = 0;
  }
  
  // Reactive block - for multiple statements
  $: {
    console.log(`Count is ${count}`);
    console.log(`Doubled is ${doubled}`);
  }
  
  function increment() {
    count += 1; // This assignment triggers reactivity
  }
  
  // Arrays and Objects
  let todos = ['Learn Svelte', 'Build an app'];
  
  function addTodo() {
    // WRONG: This won't trigger reactivity
    // todos.push('New todo');
    
    // RIGHT: Reassignment triggers reactivity
    todos = [...todos, 'New todo'];
  }
</script>

<main>
  <h2>Reactivity Demo</h2>
  
  <p>Count: {count}</p>
  <p>Doubled: {doubled}</p>
  <button on:click={increment}>Increment</button>
  
  <hr>
  
  <h3>Todos ({todos.length})</h3>
  <ul>
    {#each todos as todo}
      <li>{todo}</li>
    {/each}
  </ul>
  <button on:click={addTodo}>Add Todo</button>
</main>

<style>
  main {
    padding: 2rem;
    font-family: sans-serif;
  }
  button {
    margin: 0.5rem;
    padding: 0.5rem 1rem;
  }
  hr {
    margin: 2rem 0;
  }
</style> -->

<!-- <script>
  import { writable, readable, derived, get } from 'svelte/store';
  
  // 1. WRITABLE STORE - can read and write
  const count = writable(0);
  
  // 2. READABLE STORE - can only read (like a stream)
  const time = readable(new Date(), (set) => {
    const interval = setInterval(() => {
      set(new Date());
    }, 1000);
    
    // Cleanup function
    return () => clearInterval(interval);
  });
  
  // 3. DERIVED STORE - computed from other stores
  const doubled = derived(count, $count => $count * 2);
  const isEven = derived(count, $count => $count % 2 === 0);
  
  // 4. CUSTOM STORE with methods
  function createCounter() {
    const { subscribe, set, update } = writable(0);
    
    return {
      subscribe,
      increment: () => update(n => n + 1),
      decrement: () => update(n => n - 1),
      reset: () => set(0)
    };
  }
  
  const counter = createCounter();
  
  // Using stores
  function incrementCount() {
    count.update(n => n + 1);
  }
  
  function decrementCount() {
    count.update(n => n - 1);
  }
  
  function resetCount() {
    count.set(0);
  }
  
  // Get value without subscribing (one-time read)
  function showCurrentValue() {
    alert(`Current count: ${get(count)}`);
  }
</script>

<main>
  <h1>Svelte Stores</h1>
  
  <section>
    <h3>1. Writable Store</h3>
    <p>Count: {$count}</p>
    <p>Doubled: {$doubled}</p>
    <p>Is Even: {$isEven ? 'Yes' : 'No'}</p>
    
    <button on:click={incrementCount}>+1</button>
    <button on:click={decrementCount}>-1</button>
    <button on:click={resetCount}>Reset</button>
    <button on:click={showCurrentValue}>Show Value</button>
  </section>
  
  <hr>
  
  <section>
    <h3>2. Readable Store (Time)</h3>
    <p class="time">{$time.toLocaleTimeString()}</p>
  </section>
  
  <hr>
  
  <section>
    <h3>3. Custom Store with Methods</h3>
    <p>Custom Counter: {$counter}</p>
    <button on:click={counter.increment}>Increment</button>
    <button on:click={counter.decrement}>Decrement</button>
    <button on:click={counter.reset}>Reset</button>
  </section>
  
  <hr>
  
  <div class="info">
    <h4>Store Types:</h4>
    <ul>
      <li><strong>writable</strong> - Read/write store</li>
      <li><strong>readable</strong> - Read-only store (like streams)</li>
      <li><strong>derived</strong> - Computed from other stores</li>
      <li><strong>custom</strong> - Writable with custom methods</li>
    </ul>
    
    <h4>Usage:</h4>
    <ul>
      <li><code>$storeName</code> - Auto-subscribe in components</li>
      <li><code>store.set(value)</code> - Set value</li>
      <li><code>store.update(fn)</code> - Update based on current</li>
      <li><code>get(store)</code> - One-time read without subscribing</li>
    </ul>
  </div>
  
  <div class="note">
    <strong>Note:</strong> In a real app, stores would be in separate files:
    <pre>// stores.js
export const count = writable(0);</pre>
    <pre>// Component.svelte
import {'{count}'} from './stores.js';</pre>
  </div>
</main>

<style>
  main {
    padding: 2rem;
    max-width: 700px;
    margin: 0 auto;
    font-family: sans-serif;
  }
  
  section {
    background: #f5f5f5;
    padding: 1.5rem;
    border-radius: 8px;
    margin: 1rem 0;
  }
  
  button {
    padding: 0.5rem 1rem;
    margin: 0.5rem;
    cursor: pointer;
    background: #2196f3;
    color: white;
    border: none;
    border-radius: 4px;
  }
  
  button:hover {
    background: #1976d2;
  }
  
  .time {
    font-size: 2rem;
    font-weight: bold;
    color: #4caf50;
    text-align: center;
  }
  
  hr {
    margin: 2rem 0;
    border: none;
    border-top: 1px solid #e0e0e0;
  }
  
  .info {
    background: #e3f2fd;
    padding: 1rem;
    border-radius: 8px;
    margin-top: 1rem;
  }
  
  .info ul {
    margin: 0.5rem 0;
  }
  
  .info li {
    margin: 0.3rem 0;
  }
  
  code {
    background: #263238;
    color: #aed581;
    padding: 0.2rem 0.4rem;
    border-radius: 3px;
    font-size: 0.9rem;
  }
  
  .note {
    background: #fff3cd;
    padding: 1rem;
    border-radius: 8px;
    margin-top: 1rem;
  }
  
  pre {
    background: #263238;
    color: #aed581;
    padding: 0.5rem;
    border-radius: 4px;
    overflow-x: auto;
    margin: 0.5rem 0;
  }
</style> -->


<!-- <script>
  // Child Component (imagine this in Card.svelte)
  // export let propName; makes it a prop
  
  // In a real app, you'd have this in separate files:
  // Card.svelte would contain this:
 
  
  // Parent Component - Using the Card component
  let cards = [
    { id: 1, title: 'Svelte', description: 'A radical framework', color: 'orange' },
    { id: 2, title: 'SvelteKit', description: 'Full-stack framework', color: 'green' },
    { id: 3, title: 'Props', color: 'purple' } // description will use default
  ];
</script>

<main>
  <h1>Props Example (Inline Demo)</h1>
  
  {#each cards as card (card.id)}
    <div class="card" style="border-color: {card.color}">
      <h3>{card.title}</h3>
      <p>{card.description || 'No description'}</p>
    </div>
  {/each}
  
  <div class="note">
    <strong>Note:</strong> In a real app, you'd create a Card.svelte component
    with `export let title`, `export let description`, etc., and use it like:
    <code>&lt;Card title="Svelte" description="..." color="orange" /&gt;</code>
  </div>
</main>

<style>
  main {
    padding: 2rem;
    max-width: 600px;
    margin: 0 auto;
  }
  
  .card {
    border: 2px solid;
    padding: 1rem;
    margin: 1rem 0;
    border-radius: 8px;
    background: #f9f9f9;
  }
  
  .note {
    margin-top: 2rem;
    padding: 1rem;
    background: #fffacd;
    border-radius: 4px;
  }
  
  code {
    background: #e0e0e0;
    padding: 0.2rem 0.4rem;
    border-radius: 3px;
    font-size: 0.9rem;
  }
</style> -->

<!-- <script lang="ts">

  let loggedIn = false;
  let user: String = "";
  let score = 75;
  
  function login() {
    loggedIn = true;
    user = { name: 'Alice', role: 'admin' };
  }
  
  function logout() {
    loggedIn = false;
    user = null;
  }
  
  function changeScore(amount) {
    score += amount;
  }
</script>

<main>
  <h1>Conditional Rendering</h1>
  
  {#if loggedIn}
    <p>Welcome back, {user.name}!</p>
    <button on:click={logout}>Logout</button>
  {:else}
    <p>Please log in</p>
    <button on:click={login}>Login</button>
  {/if}
  
  <hr>
  
  <h2>Your Score: {score}</h2>
  {#if score >= 90}
    <p class="grade a">Excellent! Grade: A</p>
  {:else if score >= 80}
    <p class="grade b">Great job! Grade: B</p>
  {:else if score >= 70}
    <p class="grade c">Good work! Grade: C</p>
  {:else if score >= 60}
    <p class="grade d">Passing. Grade: D</p>
  {:else}
    <p class="grade f">Need improvement. Grade: F</p>
  {/if}
  
  <button on:click={() => changeScore(5)}>+5</button>
  <button on:click={() => changeScore(-5)}>-5</button>
  
  <hr>
  {#if loggedIn}
    {#if user.role === 'admin'}
      <div class="admin-panel">
        <h3>Admin Panel</h3>
        <p>You have special privileges</p>
      </div>
    {:else}
      <p>Regular user access</p>
    {/if}
  {/if}
</main>

<style>
  main {
    padding: 2rem;
    max-width: 600px;
    margin: 0 auto;
    font-family: sans-serif;
  }
  
  button {
    margin: 0.5rem;
    padding: 0.5rem 1rem;
    cursor: pointer;
  }
  
  hr {
    margin: 2rem 0;
  }
  
  .grade {
    padding: 1rem;
    border-radius: 8px;
    font-weight: bold;
    font-size: 1.2rem;
  }
  
  .a { background: #4caf50; color: white; }
  .b { background: #8bc34a; color: white; }
  .c { background: #ffc107; color: black; }
  .d { background: #ff9800; color: white; }
  .f { background: #f44336; color: white; }
  
  .admin-panel {
    background: #e3f2fd;
    padding: 1rem;
    border-left: 4px solid #2196f3;
    margin-top: 1rem;
  }
</style> -->

<script>
  let items = [
    { id: 1, name: 'Apple', price: 1.5 },
    { id: 2, name: 'Banana', price: 0.8 },
    { id: 3, name: 'Orange', price: 1.2 }
  ];
  
  let newItemName = '';
  let newItemPrice = '';
  
  function addItem() {
    if (newItemName && newItemPrice) {
      items = [...items, {
        id: Date.now(),
        name: newItemName,
        price: parseFloat(newItemPrice)
      }];
      newItemName = '';
      newItemPrice = '';
    }
  }
  
  function removeItem(id) {
    items = items.filter(item => item.id !== id);
  }
  
  // Keyed each block is crucial for performance
  $: total = items.reduce((sum, item) => sum + item.price, 0);
</script>

<main>
  <h1>Each Blocks (Loops)</h1>
  
  <!-- Basic each block with key (id) for performance -->
  <div class="items">
    {#each items as item (item.id)}
      <div class="item">
        <span class="name">{item.name}</span>
        <span class="price">${item.price.toFixed(2)}</span>
        <button on:click={() => removeItem(item.id)}>Remove</button>
      </div>
    {/each}
  </div>
  
  <!-- Each with index -->
  <h3>With Index:</h3>
  <ul>
    {#each items as item, i (item.id)}
      <li>{i + 1}. {item.name}</li>
    {/each}
  </ul>
  
  <!-- Else block for empty arrays -->
  {#if items.length === 0}
    <p class="empty">No items in the list!</p>
  {/if}
  
  <div class="total">
    <strong>Total: ${total.toFixed(2)}</strong>
  </div>
  
  <hr>
  
  <!-- Add new item form -->
  <div class="add-form">
    <h3>Add Item</h3>
    <input 
      type="text" 
      bind:value={newItemName} 
      placeholder="Item name"
    >
    <input 
      type="number" 
      bind:value={newItemPrice} 
      placeholder="Price"
      step="0.01"
    >
    <button on:click={addItem}>Add</button>
  </div>
</main>

<style>
  main {
    padding: 2rem;
    max-width: 600px;
    margin: 0 auto;
    font-family: sans-serif;
  }
  
  .items {
    border: 1px solid #ddd;
    border-radius: 8px;
    overflow: hidden;
  }
  
  .item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem;
    border-bottom: 1px solid #eee;
  }
  
  .item:last-child {
    border-bottom: none;
  }
  
  .name {
    flex: 1;
    font-weight: 500;
  }
  
  .price {
    margin: 0 1rem;
    color: #4caf50;
    font-weight: bold;
  }
  
  button {
    padding: 0.4rem 0.8rem;
    cursor: pointer;
    background: #f44336;
    color: white;
    border: none;
    border-radius: 4px;
  }
  
  .total {
    margin-top: 1rem;
    padding: 1rem;
    background: #e8f5e9;
    border-radius: 8px;
    text-align: right;
    font-size: 1.2rem;
  }
  
  .add-form {
    margin-top: 2rem;
  }
  
  .add-form input {
    margin: 0.5rem;
    padding: 0.5rem;
    border: 1px solid #ddd;
    border-radius: 4px;
  }
  
  .add-form button {
    background: #4caf50;
  }
  
  .empty {
    text-align: center;
    color: #999;
    padding: 2rem;
  }
  
  hr {
    margin: 2rem 0;
  }
</style>