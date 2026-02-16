<script>
  import Button from "./Button.svelte";
  const { project, openProjectModal } = $props();
</script>

<div class="card">
  <img class="image" src="{project.images[0]}" alt="Скриншот проекта"/>
  <div class="short-info">
    <h3 class="title">{project.name}</h3>
    <span class="status">{project.status}</span>
    <p class="description">{project.description}</p>
  </div>
  <div class="buttons">
    <Button text="Открыть" href={project.link}/>
    <button class="button-text grey-button" onclick={() => openProjectModal(project)}>
      Подробнее
    </button>
  </div>
</div>

<style>
  .card {
    background-color: var(--color-bg-primary);
    border: 1px solid var(--color-stroke);
    border-radius: var(--radius-m);
    padding: var(--space-4) var(--space-4);
    display: flex;
    flex-direction: column;
    gap: var(--space-4);
  }

  .image {
    border-radius: var(--radius-s);
    width: 100%;

    object-fit: cover;
  }

  .short-info {
    display: grid;
    grid-template-columns: 1fr auto;
    grid-template-rows: auto auto;
    grid-template-areas:
    "title status"
    "description description";
    row-gap: var(--space-1);
    align-items: center;
  }

  .title {
    grid-area: title;
    font-size: var(--font-size-h3);
    font-weight: 600;
  }

  .status {
    grid-area: status;
    padding: var(--space-1) var(--space-2);
    background-color: #E2FBE7;
    color: #366B4A;
    border-radius: var(--radius-m);
    font-size: var(--font-size-xsmall);
    font-weight: 500;
  }

  .description {
    grid-area: description;
    font-size: var(--font-size-small);
  }

  .buttons {
    display: flex;
    flex-direction: row;
    gap: var(--space-2);
  }

  .grey-button {
    color: var(--color-text-secondary);
    transition: 0.2s ease-in-out;
  }

  .grey-button:hover {
    cursor: pointer;
    color: var(--color-text-secondary-hovered);
  }
</style>