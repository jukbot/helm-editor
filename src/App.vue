<template>
  <div class="editor-container" ref="editorContainer" />
  <pre>{{ validationState }}</pre>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';

import { createHighlighter } from 'shiki';
import { shikiToMonaco } from '@shikijs/monaco';

import * as monaco from 'monaco-editor';
import { configureMonacoYaml } from 'monaco-yaml';

import { parse, parseDocument } from 'yaml';
import valuesSchema from './schema/helmValueSchema.js';
import yamlWorker from './yaml.worker?worker';

// ซัดไว้นอก setup เพื่อให้ Monaco ใช้ YAML worker
self.MonacoEnvironment = {
  getWorker(moduleId, label) {
    switch (label) {
      case 'yaml':
        return new yamlWorker();
      default:
        throw new Error(`Unknown worker label ${label}`);
    }
  },
};

let highlighter = null;
const editorContainer = ref(null);
const validationState = ref({ valid: true, error: null, data: null });
let editorInstance = null;

const isDark = ref(window.matchMedia('(prefers-color-scheme: dark)').matches);

window
  .matchMedia('(prefers-color-scheme: dark)')
  .addEventListener('change', (e) => {
    isDark.value = e.matches;
    monaco.editor.setTheme(e.matches ? 'github-dark' : 'github-light');
  });

const defaultValue = `replicaCount: 1
nameOverride: my-nginx
fullnameOverride: custom-fullname-nginx
image:
  repository: nginx
  tag: stable-alpine-slim
  pullPolicy: IfNotPresent
imagePullSecrets:
  - myregistrykey
service:
  type: ClusterIP
  port: 80
livenessProbe:
  enabled: true
  path: /
  httpGet:
    path: /
    port: 80
  initialDelaySeconds: 15
  periodSeconds: 20
ingress:
  enabled: true
  className: nginx
  hosts:
    - host: example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: example-tls
      hosts:
        - example.com
resources:
  limits:
    cpu: "500m"
    memory: "256Mi"
  requests:
    cpu: "250m"
    memory: "128Mi"`;

onMounted(async () => {
  // 1. โหลด Highlighter ทีเดียว
  highlighter = await createHighlighter({
    themes: ['github-light', 'github-dark'],
    langs: ['yaml'],
  });

  // 2. เอาไปแปะให้ Monaco ใช้
  shikiToMonaco(highlighter, monaco);

  // 3. สร้าง editor ปกติ
  const model = monaco.editor.createModel(
    defaultValue,
    'yaml',
    monaco.Uri.parse('file:///values.yaml')
  );

  editorInstance = monaco.editor.create(editorContainer.value, {
    model,
    theme: isDark.value ? 'github-dark' : 'github-light',
    automaticLayout: true,
    fontSize: 12,
    minimap: { enabled: false },
  });

  // 4. เพิ่ม schema validate
  configureMonacoYaml(monaco, {
    validate: true,
    enableSchemaRequest: false,
    schemas: [
      {
        uri: 'file:///values.yaml',
        fileMatch: ['file:///values.yaml'],
        schema: valuesSchema,
      },
    ],
  });

  // 5. validate ทุกครั้งที่มีการเปลี่ยน
  editorInstance.onDidChangeModelContent(() => {
    const rawYaml = editorInstance.getValue();

    try {
      const parsed = parse(rawYaml);
      validationState.value = {
        valid: true,
        error: null,
        data: parsed,
      };
    } catch (err) {
      validationState.value = {
        valid: false,
        error: err.message,
        data: null,
      };
    }
  });
});

onBeforeUnmount(() => {
  if (editorInstance) editorInstance.dispose();
});
</script>

<style>
.editor-container {
  width: 100%;
  height: 600px;
  margin-bottom: 10px;
  border: 1px solid #eee;
}
</style>
