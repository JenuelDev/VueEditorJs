<script setup lang="ts">
import { onMounted } from "vue";
import EditorJS from "@editorjs/editorjs";
import Header from "@editorjs/header";
import LinkTool from "@editorjs/link";

const props = defineProps<{
    linkToolEndpoint?: string;
}>();

onMounted(() => {
    const editor = new EditorJS({
        holder: "editorjs-container",
        tools: {
            header: Header,
            // if linkToolEndPoint is provided, add the link tool
            ...(props.linkToolEndpoint
                ? {
                      linkTool: {
                          class: LinkTool,
                          config: {
                              endpoint: props.linkToolEndpoint,
                          },
                      },
                  }
                : {}),
        },
    });
});
</script>
<template>
    <div id="editorjs-container"></div>
</template>
