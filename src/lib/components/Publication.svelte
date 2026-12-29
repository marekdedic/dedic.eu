<script lang="ts">
  import { MediaQuery } from "svelte/reactivity";

  import type { PublicationSpec } from "#lib/types/PublicationSpec.js";

  import CodeBlock from "#lib/components/CodeBlock.svelte";
  import Image from "#lib/components/Image.svelte";
  import Authors from "#lib/components/Publication/Authors.svelte";
  import Metadata from "#lib/components/Publication/Metadata.svelte";
  import SourceButtons from "#lib/components/Publication/SourceButtons.svelte";
  import Title from "#lib/components/Publication/Title.svelte";

  interface Props {
    publication: PublicationSpec;
  }

  let { publication }: Props = $props();
  const {
    abstract,
    authors,
    bib,
    biblatex,
    blogpostUrl,
    date,
    id,
    paperPdf,
    posterPdf,
    previewImage,
    tags = [],
    title,
  } = $derived(publication);

  const citations = $derived({
    ...(bib === undefined ? {} : { bibtex: bib }),
    ...(biblatex === undefined ? {} : { biblatex }),
  });
  const hasCitations = $derived(Object.keys(citations).length > 0);

  let showBib = $state(false);

  const isNarrow = new MediaQuery("max-width: 800px");
</script>

<div {id} class="publication">
  {#if isNarrow.current}
    <Title {id}>{title}</Title>
    <div class="metadata-mobile">
      <Metadata {date} inline {tags} />
    </div>
    <div class="authors">
      <Authors {authors} />
    </div>
    {#if previewImage !== undefined}
      <div class="preview preview-mobile">
        <Image alt={title} src={previewImage} />
      </div>
    {/if}
    <div class="abstract">
      {abstract}
    </div>
    <SourceButtons
      {blogpostUrl}
      {hasCitations}
      ontoggleBib={(): void => {
        showBib = !showBib;
      }}
      {paperPdf}
      {posterPdf}
    />
    {#if showBib && hasCitations}
      <CodeBlock code={citations} lineNumbers={false} />
    {/if}
  {:else}
    <div class="container">
      <div class="metadata">
        <Metadata {date} {tags} />
      </div>
      <div
        class={{
          "one-column": previewImage !== undefined,
          "two-column": previewImage === undefined,
        }}
      >
        <Title {id}>{title}</Title>
        <div class="authors">
          <Authors {authors} />
        </div>
        <div class="abstract">
          {abstract}
        </div>
        <SourceButtons
          {blogpostUrl}
          {hasCitations}
          ontoggleBib={(): void => {
            showBib = !showBib;
          }}
          {paperPdf}
          {posterPdf}
        />
      </div>
      {#if previewImage !== undefined}
        <div class="preview">
          <Image alt={title} src={previewImage} />
        </div>
      {/if}
    </div>
    {#if showBib && bib !== undefined}
      <div class="bib">
        <CodeBlock code={citations} lineNumbers={false} />
      </div>
    {/if}
  {/if}
</div>

<style>
  .abstract {
    margin-bottom: 0.5rem;
  }

  .authors {
    margin-bottom: 0.9rem;
    margin-top: 0.3rem;
  }

  .bib {
    margin-left: auto;
    max-width: 85%;
  }

  .container {
    display: flex;
  }

  .metadata {
    flex: 0 0 15%;
    padding-top: 0.5rem;
  }

  .metadata-mobile {
    padding-bottom: 0.5rem;
    padding-top: 0.2rem;
  }

  .one-column {
    flex: 0 0 50%;
    width: 50%;
  }

  .preview {
    align-items: center;
    display: flex;
    flex: 0 0 35%;
    justify-content: center;
    padding: 0 30px;
  }

  .preview-mobile {
    padding: 0 2rem 1rem;
  }

  .publication {
    border-bottom: 1px solid var(--divider-color);
    padding-bottom: 2rem;
    padding-top: 2rem;
    scroll-margin-top: 2rem;
  }

  .publication:last-of-type {
    border-bottom: none;
  }

  .two-column {
    flex: 0 0 85%;
    width: 85%;
  }
</style>
