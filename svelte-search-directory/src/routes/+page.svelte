<script lang="ts">
  type Item = {
    id: string;
    name: string;
    category: 'Game' | 'Movie' | 'Tool' | 'Framework';
    tags: string[];
    year?: number;
  };

  const items: Item[] = [
    { id: '1', name: 'SvelteKit', category: 'Framework', tags: ['frontend', 'routing', 'ssr'], year: 2020 },
    { id: '2', name: 'React', category: 'Framework', tags: ['frontend', 'components'], year: 2013 },
    { id: '3', name: 'Vue', category: 'Framework', tags: ['frontend', 'components'], year: 2014 },
    { id: '4', name: 'Prisma', category: 'Tool', tags: ['orm', 'database'], year: 2019 },
    { id: '5', name: 'PostgreSQL', category: 'Tool', tags: ['database', 'sql'], year: 1996 },
    { id: '6', name: 'Hollow Knight', category: 'Game', tags: ['metroidvania', 'indie'], year: 2017 },
    { id: '7', name: 'Zelda: Breath of the Wild', category: 'Game', tags: ['open world', 'adventure'], year: 2017 },
    { id: '8', name: 'Interstellar', category: 'Movie', tags: ['sci-fi', 'space'], year: 2014 },
    { id: '9', name: 'The Dark Knight', category: 'Movie', tags: ['action', 'crime'], year: 2008 },
    { id: '10', name: 'Tailwind CSS', category: 'Tool', tags: ['css', 'utility'], year: 2017 }
  ];

  const categories: Array<Item['category'] | 'All'> = ['All', 'Game', 'Movie', 'Tool', 'Framework'];

  let query = '';
  let category: (typeof categories)[number] = 'All';
  let activeTag: string | null = null;

  // Collect all unique tags (for chips)
  $: allTags = Array.from(new Set(items.flatMap((i) => i.tags))).sort();

  function norm(s: string) {
    return s.toLowerCase().trim();
  }

  $: q = norm(query);

  $: filtered = items.filter((item) => {
    const matchesQuery =
      q.length === 0 ||
      norm(item.name).includes(q) ||
      item.tags.some((t) => norm(t).includes(q));

    const matchesCategory = category === 'All' || item.category === category;

    const matchesTag = !activeTag || item.tags.includes(activeTag);

    return matchesQuery && matchesCategory && matchesTag;
  });

  function highlight(text: string, needle: string) {
    if (!needle) return text;
    const idx = text.toLowerCase().indexOf(needle.toLowerCase());
    if (idx === -1) return text;
    const before = text.slice(0, idx);
    const match = text.slice(idx, idx + needle.length);
    const after = text.slice(idx + needle.length);
    return `${before}<mark>${match}</mark>${after}`;
  }

  function reset() {
    query = '';
    category = 'All';
    activeTag = null;
  }
</script>

<main class="wrap">
  <section class="card">
    <header class="header">
      <div>
        <h1>Mini Directory</h1>
        <p class="sub">Search + filter with tags — built in Svelte.</p>
      </div>

      <button class="reset" type="button" on:click={reset} disabled={!query && category === 'All' && !activeTag}>
        Reset
      </button>
    </header>

    <div class="controls">
      <div class="search">
        <input
          class="input"
          placeholder="Search by name or tag…"
          bind:value={query}
          maxlength="40"
          aria-label="Search"
        />
        <div class="count">{filtered.length} results</div>
      </div>

      <div class="selectWrap">
        <label class="label" for="cat">Category</label>
        <select id="cat" class="select" bind:value={category}>
          {#each categories as c}
            <option value={c}>{c}</option>
          {/each}
        </select>
      </div>
    </div>

    <div class="chips">
      <button class:chipActive={!activeTag} class="chip" type="button" on:click={() => (activeTag = null)}>
        All tags
      </button>
      {#each allTags as tag}
        <button
          class="chip"
          class:chipActive={activeTag === tag}
          type="button"
          on:click={() => (activeTag = activeTag === tag ? null : tag)}
        >
          #{tag}
        </button>
      {/each}
    </div>

    {#if filtered.length === 0}
      <div class="empty">
        <p>No matches.</p>
        <span>Try a different search or hit reset.</span>
      </div>
    {:else}
      <ul class="list">
        {#each filtered as item (item.id)}
          <li class="row">
            <div class="left">
              <div class="name" aria-label="Item name">
                {@html highlight(item.name, q)}
              </div>
              <div class="meta">
                <span class="badge">{item.category}</span>
                {#if item.year}
                  <span class="year">{item.year}</span>
                {/if}
              </div>
            </div>

            <div class="tags">
              {#each item.tags as t}
                <button class="tag" type="button" on:click={() => (activeTag = t)} title="Filter by tag">
                  #{t}
                </button>
              {/each}
            </div>
          </li>
        {/each}
      </ul>
    {/if}
  </section>
</main>

<style>
  :global(body) {
    margin: 0;
    font-family: system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif;
    background:
      radial-gradient(1200px 600px at 20% 10%, #1b2a4a 0%, transparent 60%),
      radial-gradient(900px 500px at 90% 20%, #3a1b4a 0%, transparent 55%),
      #0b1020;
    color: #e9ecf1;
  }

  .wrap {
    min-height: 100vh;
    display: grid;
    place-items: center;
    padding: 24px;
  }

  .card {
    width: min(860px, 100%);
    background: rgba(255, 255, 255, 0.06);
    border: 1px solid rgba(255, 255, 255, 0.12);
    border-radius: 18px;
    padding: 22px;
    box-shadow: 0 20px 60px rgba(0, 0, 0, 0.45);
    backdrop-filter: blur(10px);
  }

  .header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 16px;
    margin-bottom: 14px;
  }

  h1 {
    font-size: 22px;
    margin: 0;
    letter-spacing: 0.2px;
  }

  .sub {
    margin: 6px 0 0;
    color: rgba(233, 236, 241, 0.72);
    font-size: 14px;
  }

  .reset {
    border: 1px solid rgba(255, 255, 255, 0.14);
    background: rgba(255, 255, 255, 0.10);
    color: #e9ecf1;
    padding: 10px 12px;
    border-radius: 12px;
    cursor: pointer;
    font-weight: 800;
    transition: transform 120ms ease, background 120ms ease;
  }

  .reset:hover {
    transform: translateY(-1px);
    background: rgba(255, 255, 255, 0.14);
  }

  .reset:disabled {
    opacity: 0.45;
    cursor: not-allowed;
    transform: none;
  }

  .controls {
    display: grid;
    grid-template-columns: 1fr 220px;
    gap: 12px;
    align-items: end;
  }

  @media (max-width: 720px) {
    .controls {
      grid-template-columns: 1fr;
    }
  }

  .search {
    display: grid;
    gap: 8px;
  }

  .input {
    border-radius: 14px;
    padding: 12px 12px;
    border: 1px solid rgba(255, 255, 255, 0.14);
    background: rgba(0, 0, 0, 0.22);
    color: #e9ecf1;
    outline: none;
    font-size: 15px;
    transition: border-color 150ms ease, box-shadow 150ms ease;
  }

  .input:focus {
    border-color: rgba(139, 92, 246, 0.75);
    box-shadow: 0 0 0 4px rgba(139, 92, 246, 0.18);
  }

  .count {
    font-size: 13px;
    color: rgba(233, 236, 241, 0.7);
    font-weight: 700;
  }

  .selectWrap {
    display: grid;
    gap: 8px;
  }

  .label {
    font-size: 12px;
    color: rgba(233, 236, 241, 0.72);
    font-weight: 800;
  }

  .select {
    border-radius: 14px;
    padding: 12px 12px;
    border: 1px solid rgba(255, 255, 255, 0.14);
    background: rgba(0, 0, 0, 0.22);
    color: #e9ecf1;
    outline: none;
    font-size: 14px;
  }

  .chips {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 12px;
  }

  .chip {
    border: 1px solid rgba(255, 255, 255, 0.14);
    background: rgba(255, 255, 255, 0.06);
    color: rgba(233, 236, 241, 0.82);
    padding: 8px 10px;
    border-radius: 999px;
    cursor: pointer;
    font-weight: 800;
    font-size: 13px;
    transition: transform 120ms ease, background 120ms ease;
  }

  .chip:hover {
    transform: translateY(-1px);
    background: rgba(255, 255, 255, 0.10);
  }

  .chipActive {
    background: rgba(139, 92, 246, 0.22);
    color: #e9ecf1;
  }

  .empty {
    margin-top: 16px;
    padding: 18px;
    border-radius: 16px;
    border: 1px dashed rgba(255, 255, 255, 0.18);
    text-align: center;
  }

  .empty p {
    margin: 0;
    font-weight: 900;
  }

  .empty span {
    display: block;
    margin-top: 6px;
    font-size: 14px;
    color: rgba(233, 236, 241, 0.65);
  }

  .list {
    margin: 14px 0 0;
    padding: 0;
    list-style: none;
    display: grid;
    gap: 10px;
  }

  .row {
    display: grid;
    grid-template-columns: 1fr auto;
    gap: 12px;
    align-items: center;
    padding: 14px;
    border-radius: 16px;
    border: 1px solid rgba(255, 255, 255, 0.12);
    background: rgba(255, 255, 255, 0.05);
    transition: transform 120ms ease, background 120ms ease, border-color 120ms ease;
    animation: pop 140ms ease-out;
  }

  .row:hover {
    transform: translateY(-1px);
    background: rgba(255, 255, 255, 0.07);
    border-color: rgba(255, 255, 255, 0.18);
  }

  @keyframes pop {
    from {
      transform: translateY(4px);
      opacity: 0.6;
    }
    to {
      transform: translateY(0px);
      opacity: 1;
    }
  }

  .left {
    display: grid;
    gap: 6px;
  }

  .name {
    font-size: 16px;
    font-weight: 900;
    line-height: 1.3;
  }

  :global(mark) {
    background: rgba(251, 191, 36, 0.22);
    color: #fbbf24;
    padding: 0 2px;
    border-radius: 6px;
  }

  .meta {
    display: flex;
    align-items: center;
    gap: 8px;
    color: rgba(233, 236, 241, 0.7);
    font-size: 13px;
    font-weight: 700;
  }

  .badge {
    border: 1px solid rgba(255, 255, 255, 0.14);
    background: rgba(255, 255, 255, 0.06);
    padding: 4px 8px;
    border-radius: 999px;
  }

  .year {
    opacity: 0.85;
  }

  .tags {
    display: flex;
    flex-wrap: wrap;
    justify-content: flex-end;
    gap: 8px;
  }

  .tag {
    border: 1px solid rgba(255, 255, 255, 0.14);
    background: rgba(0, 0, 0, 0.18);
    color: rgba(233, 236, 241, 0.82);
    padding: 8px 10px;
    border-radius: 999px;
    cursor: pointer;
    font-weight: 800;
    font-size: 13px;
  }

  .tag:hover {
    border-color: rgba(139, 92, 246, 0.45);
  }
</style>
