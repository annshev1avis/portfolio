<script>
  const { experience } = $props();
</script>

<div class="card">
  <h3 class="name">{experience.position}</h3>
  <div class="details">
    <p class="text">{experience.company}</p>
    <p class="text">/</p>
    <p class="text">{experience.country}</p>
  </div>
  <p class="text period">{experience.period}</p>
  <ul class="list">
    {#each experience.points as point}
      <li class="list-item">{point}</li>
    {/each}
  </ul>
</div>

<style>
  .card {
    padding: var(--space-5);
    border: 1px solid var(--color-stroke);
    border-radius: var(--radius-m);
    display: flex;
    flex-direction: column;
    gap: var(--space-2);
    width: 75%;
  }

  .name {
    font-size: var(--font-size-h3);
    font-weight: 600;
  }

  .details {
    display: flex;
    flex-direction: row;
    gap: var(--space-2);
  }

  .period {
    font-size: var(--font-size-small);
    color: var(--color-text-secondary);
  }

  .list {
    list-style: inside;
  }

  .list-item {
    font-size: var(--font-size-small);
  }

  @media (width < 600px) {
    .card {
      width: 100%;
    }
  }
</style>