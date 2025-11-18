<script lang="ts">
  import {
    Button,
    Column,
    Content,
    Grid, ProgressBar,
    Row, TextArea,
    TextInput
  } from "carbon-components-svelte";
  import {onMount} from "svelte";

  import TranslateWorker from "$lib/workers/translaetion_worker?worker"
  import LanguageSelector from "./LanguageSelector.svelte";

  // Model loading
  let ready = $state(false);
  let disabled = $state(false);
  let progressItems = $state([] as any[]);

  // Inputs and outputs
  let input = $state("I love walking my dog.");
  let sourceLanguage = $state("eng_Latn");
  let targetLanguage = $state("fra_Latn");
  let output = $state("");

  let tWorker: Worker | null = null
  onMount(() => {
    tWorker ??= new TranslateWorker()

    const onMessageReceived = (e: any) => {
      switch (e.data.status) {
        case "initiate":
          // Model file start load: add a new progress item to the list.
          ready = false;
          progressItems = [...progressItems, e.data];
          break;

        case "progress":
          // Model file progress: update one of the progress items.
          progressItems =
            progressItems.map((item) => {
              if (item.file === e.data.file) {
                return {...item, progress: e.data.progress};
              }
              return item;
            })
          break;

        case "done":
          // Model file loaded: remove the progress item from the list.
          progressItems = progressItems.filter((item) => item.file !== e.data.file)
          break;

        case "ready":
          // Pipeline ready: the worker is ready to accept messages.
          ready = true;
          break;

        case "update":
          // Generation update: update the output text.
          output = output + e.data.output;
          break;

        case "complete":
          // Generation complete: re-enable the "Translate" button
          disabled = false
          break;
      }
    };

    tWorker.addEventListener("message", onMessageReceived)

    return () => tWorker?.removeEventListener("message", onMessageReceived);
  })

  const translate = () => {
    disabled = true
    output = ""
    tWorker?.postMessage({
      text: input,
      src_lang: sourceLanguage,
      tgt_lang: targetLanguage,
    });
  };


</script>
<Content>
    <Grid fullWidth>
        <Row padding>
            <Column><h1>Translator (Svelte + TransformerJS) </h1></Column>
        </Row>
        <Row >
            <Column>
                <LanguageSelector labelText="source language"
                                  bind:selected={sourceLanguage}/>
            </Column>
            <Column>
                <LanguageSelector labelText="target language"
                                  bind:selected={targetLanguage}/>
            </Column>
        </Row>
        <Row padding>
            <Column style="display: flex; align-items: center; gap: 8px;">
                <TextInput bind:value={input}/>
                <Button size="field" disabled={disabled} onclick={translate}>
                    Translate
                </Button>
            </Column>
        </Row>
        <Row>
            <Column>
                <TextArea value={output} readonly={true}/>
            </Column>
        </Row>
        {#if !ready}
            <Row padding>
                <Column>
                    {#each progressItems as {progress, file}}
                        <ProgressBar
                                value={progress}
                                labelText={file}
                                helperText="loading..."
                        />
                    {/each}
                </Column>
            </Row>
        {/if}
    </Grid>
</Content>

<style lang="css">

</style>
