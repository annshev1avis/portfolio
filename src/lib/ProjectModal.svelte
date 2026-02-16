<script>
  import Button from "./Button.svelte";
  import Pill from "./Pill.svelte";
  import Slider from "./Slider.svelte";
  const { project, closeProjectModal } = $props();

  function preventClosing (event) {
    event.stopPropagation();
  }
</script>

<div class="overlay" onclick={closeProjectModal} aria-hidden="true">
  <div class="container">
    <div class="card" onclick={preventClosing}>

      <Slider images={project.images} />

      <div class="short-info">
        <h3 class="title">{project.name}</h3>
        <span class="status">{project.status}</span>
        <p class="description">{project.description}</p>
      </div>

      <div class="buttons">
        <Button text="Открыть" href={project.link}/>
        <button class="button-text grey-button" onclick={() => closeProjectModal()}>
          Закрыть
        </button>
      </div>

      <div class="stack">
        <h4 class="stack-title">Используемый стек</h4>
        <div class="stack-list">
          {#each project.stack as tech}
            <Pill name={tech.name} image_src={tech.img}/>
          {/each}
        </div>
        <Button
          text="Открыть на GitHub"
          href={project.github}
          img_src="/images/github.svg"
          color="white"/>
      </div>

    </div>
  </div>
</div>


<style>
  .overlay {
    background-color: rgba(0, 0, 0, 0.393);
    position: fixed;
    width: 100%;
    height: 100%;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
  }

  .card {
    background-color: var(--color-bg-primary);
    border: 1px solid var(--color-stroke);
    border-radius: var(--radius-m);
    padding: var(--space-4) var(--space-4);
    display: flex;
    flex-direction: column;
    gap: var(--space-5);
    margin-top: 5vh;
    width: 720px;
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

  .stack {
    display: flex;
    flex-direction: column;
    gap: var(--space-3);
  }

  .stack-title {
    font-size: var(--font-size-p);
    font-weight: 600;
  }

  .stack-list {
    display: flex;
    flex-direction: row;
    flex-wrap: wrap;
    gap: var(--space-3);
  }

  @media (width < 1000px) {
    .card {
      width: 100%;
    }
  }

  @media (width < 600px) {
    .card {
      margin-top: 15vh;
    }
  }
</style>