<template>
  <section id="vps" class="vps-section">
    <div class="container">

      <div class="vps-header">
        <h2>Konfigurasi VPS</h2>
        <p>
          Konfigurasi VPS disesuaikan dengan ketersediaan server.
          Untuk kebutuhan khusus, silakan hubungi kami.
        </p>
      </div>

      <div class="vps-grid">

        <!-- LEFT -->
        <div class="card">
          <h3>Spesifikasi VPS</h3>

          <!-- CPU -->
          <div class="form-group">
            <label>CPU Core</label>
            <select v-model="cpu">
              <option v-for="c in cpuList" :key="c" :value="c">
                {{ c }} Core
              </option>
            </select>
          </div>

          <!-- RAM -->
          <div class="form-group">
            <label>RAM</label>
            <select v-model="ram">
              <option
                v-for="r in availableRam"
                :key="r"
                :value="r"
              >
                {{ r }} GB
              </option>
            </select>
          </div>

          <!-- SSD -->
          <div class="form-group">
            <label>NVMe SSD</label>
            <select v-model="ssd">
              <option
                v-for="s in availableSsd"
                :key="s"
                :value="s"
              >
                {{ s }} GB
              </option>
            </select>
          </div>

          <!-- OS -->
          <div class="form-group">
            <label>Sistem Operasi</label>
            <select v-model="osType">
              <option
                v-for="o in availableOs"
                :key="o"
                :value="o"
              >
                {{ o === 'linux'
                  ? 'Linux'
                  : 'Windows Server'
                }}
              </option>
            </select>
          </div>

          <!-- OS DETAIL -->
          <div class="form-group">
            <label>Versi OS</label>
            <select v-model="osDetail">
              <option
                v-for="d in availableOsDetail"
                :key="d"
                :value="d"
              >
                {{ d }}
              </option>
            </select>
          </div>
        </div>

        <!-- RIGHT -->
        <div class="card summary">
          <h3>Ringkasan VPS</h3>

          <ul class="spec-list">
            <li><span>CPU</span><strong>{{ cpu }} Core</strong></li>
            <li><span>RAM</span><strong>{{ ram }} GB</strong></li>
            <li><span>SSD</span><strong>{{ ssd }} GB NVMe</strong></li>
            <li>
              <span>OS</span>
              <strong>
                {{ osType === 'linux'
                  ? osDetail
                  : 'Windows Server ' + osDetail
                }}
              </strong>
            </li>
          </ul>

          <div class="price-box">
            <p>Estimasi Harga / Bulan</p>
            <h2>Rp {{ totalHarga.toLocaleString('id-ID') }}</h2>
          </div>

          <p v-if="isCustom" class="custom-note">
            ⚠️ Spesifikasi ini termasuk konfigurasi khusus.
            Silakan hubungi admin untuk penawaran terbaik.
          </p>

          <button class="btn-order" @click="orderWA">
            Konsultasi via WhatsApp
          </button>
        </div>

      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed, watch } from 'vue'

/* ===== SPEC MATRIX ===== */
const specMatrix = {
  1: { ram: [1, 2], ssd: [20, 40], os: ['linux'] },
  2: { ram: [2, 4], ssd: [40, 80], os: ['linux'] },
  4: { ram: [4, 6, 8], ssd: [80, 160], os: ['linux', 'windows'] },
  8: { ram: [4, 6], ssd: [160, 240], os: ['linux', 'windows'] },
  12:{ ram: [8, 16], ssd: [240, 320], os: ['linux', 'windows'] }
}

/* ===== STATE ===== */
const cpuList = Object.keys(specMatrix).map(Number)

const cpu = ref(cpuList[0])
const ram = ref(specMatrix[cpu.value].ram[0])
const ssd = ref(specMatrix[cpu.value].ssd[0])
const osType = ref(specMatrix[cpu.value].os[0])
const osDetail = ref('Ubuntu 22.04 LTS')

/* ===== COMPUTED ===== */
const availableRam = computed(() => specMatrix[cpu.value].ram)
const availableSsd = computed(() => specMatrix[cpu.value].ssd)
const availableOs  = computed(() => specMatrix[cpu.value].os)

const availableOsDetail = computed(() => {
  return osType.value === 'linux'
    ? ['Ubuntu 22.04 LTS', 'Debian 12', 'AlmaLinux 9']
    : ['2019', '2022']
})

/* ===== WATCH SYNC ===== */
watch(cpu, (v) => {
  ram.value = specMatrix[v].ram[0]
  ssd.value = specMatrix[v].ssd[0]
  osType.value = specMatrix[v].os[0]
})

watch(osType, (v) => {
  osDetail.value = v === 'linux'
    ? 'Ubuntu 22.04 LTS'
    : '2022'
})

/* ===== PRICE ===== */
const totalHarga = computed(() =>
  cpu.value * 70000 +
  ram.value * 40000 +
  ssd.value * 1200 +
  (osType.value === 'windows' ? 200000 : 0)
)

const isCustom = computed(() =>
  cpu.value >= 8 || ram.value >= 8 || ssd.value >= 240
)

/* ===== WA ===== */
const orderWA = () => {
  const msg = `
Halo Admin PayaNet,
Saya ingin konsultasi VPS:

CPU     : ${cpu.value} Core
RAM     : ${ram.value} GB
SSD     : ${ssd.value} GB NVMe
OS      : ${osType.value === 'linux'
  ? osDetail.value
  : 'Windows Server ' + osDetail.value}

Harga Estimasi:
Rp ${totalHarga.value.toLocaleString('id-ID')} / bulan
`.trim()

  window.open(
    `https://wa.me/62895405501970?text=${encodeURIComponent(msg)}`,
    '_blank'
  )
}
</script>

<style scoped>
.vps-grid {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  gap: 32px;
}
.form-group { margin-bottom: 16px; }
select {
  width: 100%;
  padding: 12px;
  border-radius: 14px;
}
.spec-list {
  list-style: none;
  padding: 0;
}
.spec-list li {
  display: flex;
  justify-content: space-between;
  padding: 10px 0;
  border-bottom: 1px dashed #ddd;
}
.price-box {
  text-align: center;
  margin: 20px 0;
}
.custom-note {
  background: #fff7ed;
  padding: 12px;
  border-radius: 12px;
  font-size: 13px;
}
.btn-order {
  width: 100%;
  padding: 16px;
  border-radius: 18px;
  background: linear-gradient(135deg, #2563eb, #1e40af);
  color: white;
  border: none;
}
@media (max-width: 1024px) {
  .vps-grid { grid-template-columns: 1fr; }
}
</style>
