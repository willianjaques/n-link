<template>
  <div>
    <h2 class="text-center text-xl select-text">
      {{ calculatorName }}
    </h2>

    <h3 class="text-center select-text">
      OS {{ formatVersion(version) }}
    </h3>

    <h3 class="text-center text-xs select-text">
      {{ calculatorId }}
    </h3>

    <br>

    <div v-if="hasStorage" :title="`${formatSize(freeStorage)} free`">
      <small class="block select-text">
        Storage: {{ formatSize(totalStorage - freeStorage) }} / {{ formatSize(totalStorage) }} used
      </small>
      <div class="mb-2 bg-gray-300 rounded-full">
        <div
          :style="{ width: `${storageUsedPercent}%` }"
          class="bg-blue-500 py-1 rounded-full"
        />
      </div>
    </div>

    <div v-if="hasRam" :title="`${formatSize(freeRam)} free`">
      <small class="block select-text">
        RAM: {{ formatSize(totalRam - freeRam) }} / {{ formatSize(totalRam) }} used
      </small>
      <div class="mb-2 bg-gray-300 rounded-full">
        <div
          :style="{ width: `${ramUsedPercent}%` }"
          class="bg-teal-400 py-1 rounded-full"
        />
      </div>
    </div>

    <small v-if="boot1Version" class="block select-text">
      Boot1: {{ formatVersion(boot1Version) }}
    </small>

    <small v-if="boot2Version" class="block select-text">
      Boot2: {{ formatVersion(boot2Version) }}
    </small>

    <button class="mt-4 button" @click="refresh" :disabled="refreshing">
      <div class="flex">
        <div v-if="refreshing" class="lds-dual-ring"/>
        Refresh
      </div>
    </button>

    <button
      v-if="osExtension"
      class="mt-4 button gray-button"
      @click="nativeUpload ? $refs.upload.click() : $devices.uploadOs(dev, osExtension.split('.').pop())"
    >
      Upload OS
    </button>

    <input
      v-if="nativeUpload && osExtension"
      ref="upload"
      type="file"
      class="hidden"
      :accept="osExtension"
      @change="uploadNative"
    />
  </div>
</template>

<script lang="ts">
import {Component, Prop, Vue} from 'vue-property-decorator';
import type {Info, Version} from './devices';
import fileSize from "filesize";

@Component
export default class CalcInfo extends Vue {
  @Prop({type: Object, required: true}) private info!: Info;
  @Prop({type: String, required: true}) private dev!: string;
  @Prop({type: Boolean, default: false}) private nativeUpload!: boolean;

  refreshing = false;

  get calculatorName() {
    return this.read("name") || "Unknown calculator";
  }

  get calculatorId() {
    return this.read("id") || "";
  }

  get version() {
    return this.read("version");
  }

  get boot1Version() {
    return this.read("boot1_version", "boot1Version");
  }

  get boot2Version() {
    return this.read("boot2_version", "boot2Version");
  }

  get osExtension() {
    return this.read("os_extension", "osExtension");
  }

  get totalStorage() {
    return this.readNumber("total_storage", "totalStorage");
  }

  get freeStorage() {
    return this.readNumber("free_storage", "freeStorage");
  }

  get totalRam() {
    return this.readNumber("total_ram", "totalRam");
  }

  get freeRam() {
    return this.readNumber("free_ram", "freeRam");
  }

  get hasStorage() {
    return this.totalStorage > 0 && this.freeStorage >= 0;
  }

  get hasRam() {
    return this.totalRam > 0 && this.freeRam >= 0;
  }

  get storageUsedPercent() {
    if (!this.hasStorage) return 0;
    return Math.max(0, Math.min(100, 100 - (this.freeStorage / this.totalStorage) * 100));
  }

  get ramUsedPercent() {
    if (!this.hasRam) return 0;
    return Math.max(0, Math.min(100, 100 - (this.freeRam / this.totalRam) * 100));
  }

  read(...keys: string[]) {
    const data = this.info as any;
    for (const key of keys) {
      if (data && data[key] !== undefined && data[key] !== null) {
        return data[key];
      }
    }
    return undefined;
  }

  readNumber(...keys: string[]) {
    const value = this.read(...keys);
    return typeof value === "number" ? value : 0;
  }

  formatSize(size: number) {
    return fileSize(size, {round: 1});
  }

  formatVersion(version?: Version) {
    const v = version as any;
    if (!v) return "unknown";

    const major = v.major ?? 0;
    const minor = v.minor ?? 0;
    const patch = v.patch ?? 0;
    const build = v.build ?? 0;

    return `${major}.${minor}.${patch}.${build}`;
  }

  async refresh() {
    this.refreshing = true;
    try {
      await this.$devices.update(this.dev);
    } catch (e) {
      console.error(e);
    }
    this.refreshing = false;
  }

  uploadNative(e: Event & { target: HTMLInputElement }) {
    const file = e.target.files?.[0];
    if (file) this.$devices.uploadOsFile(this.dev, file);
  }
}
</script>

<style scoped lang="scss">
.button {
  @apply bg-blue-500 text-white rounded px-6 py-2.5 font-bold;
  &:disabled {
    cursor: not-allowed;
    opacity: 0.75;
  }

  &:focus {
    outline: none;
  }
}

.gray-button {
  @apply bg-gray-400 text-gray-800;
}

.lds-dual-ring {
  $scale-factor: 0.2;
  margin-right: 64px * $scale-factor + 8px;
  margin-bottom: 64px * $scale-factor;
  width: 0;
  height: 64px * $scale-factor * 0.8;
  transform: scale($scale-factor);
}

.lds-dual-ring:after {
  content: " ";
  display: block;
  width: 64px;
  height: 64px;
  margin: 8px;
  border-radius: 50%;
  border: 6px solid white;
  border-color: white transparent white transparent;
  animation: lds-dual-ring 1.2s linear infinite;
}
</style>
