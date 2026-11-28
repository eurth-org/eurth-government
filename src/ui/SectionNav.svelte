<script lang="ts">
  import {
    faChevronDown,
    faChevronLeft,
    faChevronRight,
    faChevronUp,
    faFlag,
    faMagnifyingGlass,
    faXmark,
    type IconDefinition,
  } from '@fortawesome/free-solid-svg-icons';
  import { calm } from '@eurth/style';
  import { scale } from 'svelte/transition';
  import Coin from './Coin.svelte';
  import Icon from './Icon.svelte';

  interface Section {
    id: string;
    name: string;
    icon: IconDefinition;
    swatch: string;
  }

  let {
    sections,
    current,
    name,
    hitCounts,
    hitCount,
    hit,
    review = null,
    onsearch,
    onstep,
    onclose,
  }: {
    sections: Section[];
    current: string;
    name: string;
    /** Search matches per section. */
    hitCounts: Record<string, number>;
    hitCount: number;
    /** Which match the visitor is on, from 0. */
    hit: number;
    /**
     * Settings picked out elsewhere (a check's "Show settings", a label's "Based on"), named
     * here. They stay highlighted, and the visitor steps through them, until closed.
     */
    review?: string | null;
    onsearch: (query: string) => void;
    onstep: (direction: 1 | -1) => void;
    onclose: () => void;
  } = $props();

  let query = $state('');
  const reviewing = $derived(!!review && !query.trim());
  let timer: ReturnType<typeof setTimeout> | undefined;
  let list: HTMLUListElement;

  // How far down the page you are, as a thin bar along the bottom of the sticky bar. Once
  // Governmint's own row of actions (.header, in App.svelte) has scrolled away, the Eurth coin
  // joins the bar as a way back to the top.
  let progress = $state(0);
  let away = $state(false);
  $effect(() => {
    const update = () => {
      const max = document.documentElement.scrollHeight - innerHeight;
      progress = max > 0 ? Math.min(100, (scrollY / max) * 100) : 0;
      away = (document.querySelector('.header')?.getBoundingClientRect().bottom ?? 0) < 0;
    };
    update();
    addEventListener('scroll', update, { passive: true });
    addEventListener('resize', update);
    return () => {
      removeEventListener('scroll', update);
      removeEventListener('resize', update);
    };
  });

  // Whether more chips are hidden to the left or right, to show arrows and a fade on that side.
  let more = $state({ left: false, right: false });
  function measure() {
    if (!list) return;
    more = {
      left: list.scrollLeft > 2,
      right: list.scrollLeft + list.clientWidth < list.scrollWidth - 2,
    };
  }
  $effect(() => {
    measure();
    const observer = new ResizeObserver(measure);
    observer.observe(list);
    return () => observer.disconnect();
  });

  function scrollChips(direction: 1 | -1) {
    list.scrollBy({ left: direction * list.clientWidth * 0.7, behavior: calm() ? 'auto' : 'smooth' });
  }

  function search() {
    clearTimeout(timer);
    timer = setTimeout(() => onsearch(query.trim()), 250);
  }

  // Enter goes to the next match, Shift+Enter to the previous; Escape clears the search.
  function keys(event: KeyboardEvent) {
    if (event.key === 'Escape') {
      query = '';
      clearTimeout(timer);
      onsearch('');
    }
  }

  // Keep the current section's chip in view when the list scrolls sideways. Only the list
  // scrolls: scrollIntoView would move the page too.
  $effect(() => {
    const chip = list?.querySelector<HTMLElement>(`[href="#${current}"]`);
    if (!chip) return;
    const left = chip.offsetLeft - list.offsetLeft;
    if (left < list.scrollLeft || left + chip.offsetWidth > list.scrollLeft + list.clientWidth) {
      list.scrollTo({ left: left - 16, behavior: calm() ? 'auto' : 'smooth' });
    }
  });
</script>

<nav class="nav" aria-label="Sections">
  <div class="inner">
    {#if away}
      <button
        class="to-top"
        aria-label="Back to the top"
        data-tip="Back to the top"
        data-tip-align="start"
        transition:scale={{ duration: calm() ? 0 : 200, start: 0.6 }}
        onclick={() => scrollTo({ top: 0, behavior: calm() ? 'auto' : 'smooth' })}
      >
        <Coin size={30} />
      </button>
    {/if}
    <form
      class="search"
      role="search"
      onsubmit={(e) => {
        e.preventDefault();
        clearTimeout(timer);
        if (!hitCount) onsearch(query.trim());
        else onstep((e.submitter as HTMLElement | null)?.dataset.step === '-1' ? -1 : 1);
      }}
    >
      <label class="visually-hidden" for="setting-search">Search settings</label>
      <Icon icon={faMagnifyingGlass} />
      {#if reviewing}
        <span class="review">{review}</span>
      {/if}
      <input
        id="setting-search"
        class:hidden={reviewing}
        maxlength="100"
        autocomplete="off"
        type="search"
        placeholder="Search settings"
        bind:value={query}
        oninput={search}
        onkeydown={(e) => {
          keys(e);
          if (e.key === 'Enter' && e.shiftKey) {
            e.preventDefault();
            onstep(-1);
          }
        }}
      />
      {#if query.trim() || reviewing}
        <span class="found" aria-live="polite">{hitCount ? `${hit + 1} of ${hitCount}` : 'No matches'}</span>
        <button class="step" type="button" aria-label="Previous" disabled={!hitCount} onclick={() => onstep(-1)}>
          <Icon icon={faChevronUp} />
        </button>
        <button class="step" type="submit" aria-label="Next" disabled={!hitCount}>
          <Icon icon={faChevronDown} />
        </button>
      {/if}
      {#if reviewing}
        <button class="step" type="button" aria-label="Done" onclick={onclose}>
          <Icon icon={faXmark} />
        </button>
      {/if}
    </form>
    <div class="chips-wrap" class:more-left={more.left} class:more-right={more.right}>
      {#if more.left}
        <button class="scroll left" aria-label="Show earlier sections" onclick={() => scrollChips(-1)}>
          <Icon icon={faChevronLeft} />
        </button>
      {/if}
    <ul class="chips" bind:this={list} onscroll={measure}>
      {#each sections as section (section.id)}
        <li>
          <a
            href="#{section.id}"
            aria-current={current === section.id ? 'location' : undefined}
            style:--swatch={section.swatch}
          >
            <span class="chip-icon"><Icon icon={section.icon} /></span>
            <span class="chip-label" data-label={section.name}>{section.name}</span>
            {#if hitCounts[section.id]}
              <span class="hits" aria-label="{hitCounts[section.id]} search matches">{hitCounts[section.id]}</span>
            {/if}
          </a>
        </li>
      {/each}
      <li class="small-only">
        <a href="#results" aria-current={current === 'results' ? 'location' : undefined}>
          <Icon icon={faFlag} />
          <span class="chip-label" data-label="Result">Result</span>
        </a>
      </li>
    </ul>
      {#if more.right}
        <button class="scroll right" aria-label="Show more sections" onclick={() => scrollChips(1)}>
          <Icon icon={faChevronRight} />
        </button>
      {/if}
    </div>
  </div>
  <p class="name small-only">{name}</p>
  <div class="progress" aria-hidden="true"><span style:width="{progress}%"></span></div>
</nav>

<style>
  /* Under the suite's pinned name line (@eurth/style sets --eu-sticky-top; 0 without it). */
  .nav {
    position: sticky;
    top: var(--eu-sticky-top, 0px);
    z-index: 2;
    background: var(--header);
    border-bottom: 1px solid var(--line);
  }

  .inner {
    max-width: 1200px;
    margin: 0 auto;
    padding: var(--space-2) var(--space-4);
    display: flex;
    align-items: center;
    gap: var(--space-3);
  }

  .to-top {
    display: grid;
    flex: none;
    place-items: center;
    padding: 0;
    border: 0;
    border-radius: 50%;
    background: none;
    cursor: pointer;
  }

  .search {
    display: flex;
    align-items: center;
    gap: var(--space-2);
    flex: none;
    padding: 0 var(--space-2);
    border: 1px solid var(--line-strong);
    border-radius: var(--radius-control);
    background: var(--surface);
    color: var(--ink-muted);
  }

  .search input {
    width: 11rem;
    padding: 6px 0;
    border: 0;
    background: transparent;
    color: var(--ink);
  }

  .search input:focus-visible {
    outline: none;
  }

  .search:focus-within {
    outline: 2px solid var(--focus-ring);
    outline-offset: 2px;
  }

  /* While stepping through picked-out settings, their name stands in for the search box. */
  .review {
    max-width: 11rem;
    padding: 6px 0;
    overflow: hidden;
    color: var(--ink);
    font-weight: 600;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .search input.hidden {
    display: none;
  }

  .found {
    font-size: 13px;
    white-space: nowrap;
    font-variant-numeric: tabular-nums;
  }

  .step {
    display: inline-grid;
    place-items: center;
    width: 24px;
    height: 24px;
    padding: 0;
    border: 0;
    border-radius: var(--radius-control);
    background: transparent;
    color: var(--ink);
    cursor: pointer;
  }

  .step:hover:not(:disabled) {
    background: var(--hover);
  }

  .step:disabled {
    color: var(--ink-muted);
    cursor: default;
  }

  /* How many search matches a section holds. */
  .hits {
    min-width: 18px;
    padding: 0 5px;
    border-radius: 999px;
    background: var(--flash);
    color: var(--ink);
    font-size: 12px;
    font-weight: 700;
    text-align: center;
  }

  .chips {
    display: flex;
    gap: var(--space-1);
    margin: 0;
    padding: 2px;
    list-style: none;
    overflow-x: auto;
    scrollbar-width: none;
  }

  /* More sections off to one side: a fade and an arrow on that side. */
  .chips-wrap {
    position: relative;
    display: flex;
    min-width: 0;
    flex: 1;
  }

  .chips-wrap .chips {
    flex: 1;
  }

  .more-left .chips {
    mask-image: linear-gradient(to right, transparent 0, #000 48px);
  }

  .more-right .chips {
    mask-image: linear-gradient(to left, transparent 0, #000 48px);
  }

  .more-left.more-right .chips {
    mask-image: linear-gradient(to right, transparent 0, #000 48px, #000 calc(100% - 48px), transparent 100%);
  }

  .scroll {
    position: absolute;
    top: 50%;
    z-index: 1;
    display: inline-grid;
    place-items: center;
    width: 28px;
    height: 28px;
    padding: 0;
    border: 1px solid var(--line-strong);
    border-radius: 50%;
    background: var(--surface);
    color: var(--ink);
    transform: translateY(-50%);
    cursor: pointer;
  }

  .scroll:hover {
    background: var(--hover);
  }

  .scroll.left {
    left: 0;
  }

  .scroll.right {
    right: 0;
  }

  .chips a {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 6px 10px;
    color: var(--ink);
    text-decoration: none;
    white-space: nowrap;
    font-size: 14px;
    transition:
      background-color 0.15s,
      box-shadow 0.25s;
  }

  .chips a:hover {
    background: var(--hover);
  }

  /* Where you are: the current section's chip, underlined in its own colour. */
  .chips a[aria-current] {
    font-weight: 700;
    box-shadow: inset 0 -3px 0 var(--swatch);
  }

  /* Each label keeps room for its bold self (an invisible bold copy sets the width), so chips
     don't shift as the current one turns bold. */
  .chip-label {
    display: inline-grid;
  }

  .chip-label::after {
    content: attr(data-label) / '';
    height: 0;
    visibility: hidden;
    font-weight: 700;
    user-select: none;
    pointer-events: none;
  }

  .chip-label,
  .chip-label::after {
    grid-area: 1 / 1;
  }

  .chip-icon {
    display: inline-flex;
    color: var(--swatch);
  }

  /* Section icons give a little nudge under the pointer. */
  @media (prefers-reduced-motion: no-preference) {
    .chip-icon {
      transition: transform 0.2s cubic-bezier(0.3, 1.6, 0.6, 1);
    }

    .chips a:hover .chip-icon {
      transform: translateY(-2px) rotate(-8deg);
    }
  }

  .progress {
    height: 3px;
    background: var(--line);
  }

  .progress span {
    display: block;
    height: 100%;
    background: var(--eurth-blue);
  }


  .name {
    margin: 0;
    padding: 0 var(--space-4) var(--space-2);
    font-weight: 700;
  }

  .small-only {
    display: none;
  }

  @media (max-width: 899px) {
    .small-only {
      display: block;
    }

    .inner {
      flex-wrap: wrap;
      gap: var(--space-2);
    }

    /* The search fills the row, leaving room for the coin beside it when it's there. */
    .search {
      flex: 1 1 0;
      min-width: 0;
    }

    .search input {
      width: 100%;
    }

    .chips-wrap {
      flex: 1 1 100%;
    }
  }
</style>
