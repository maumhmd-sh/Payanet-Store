<template>
  <section id="vps" class="vps-section bg-soft">
    <div class="container">

      <!-- HEADER -->
      <div class="vps-header">
        <h2>Konfigurasi VPS Anda</h2>
        <p>
          Pilih spesifikasi VPS sesuai kebutuhan Anda.
          Diskon pembelian pertama akan dikonfirmasi oleh admin.
        </p>
      </div>

      <div class="vps-grid">

        <!-- LEFT : KONFIGURASI -->
        <div class="card vps-card">
          <h3>Spesifikasi VPS</h3>

          <!-- CPU -->
          <div class="form-group">
            <label>CPU Core</label>
            <select v-model="cpu">
              <option
                v-for="c in cpuList"
                :key="c"
                :value="c"
              >
                {{ c }} Core
              </option>
            </select>
          </div>

          <!-- RAM -->
          <div class="form-group">
            <label>RAM</label>
            <select v-model="ram">
              <option
                v-for="r in ramList"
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
                v-for="s in ssdList"
                :key="s"
                :value="s"
              >
                {{ s }} GB
              </option>
            </select>
          </div>

          <!-- OS TYPE -->
          <div class="form-group">
            <label>Sistem Operasi</label>
            <select v-model="osType">
              <option
                v-for="o in osTypeList"
                :key="o"
                :value="o"
              >
                {{ o }}
              </option>
            </select>
          </div>

          <!-- OS DETAIL -->
          <div class="form-group">
            <label>
              {{ osType === 'Linux' ? 'Distribusi Linux' : 'Windows Server' }}
            </label>
            <select v-model="osDetail">
              <option
                v-for="d in osDetailList"
                :key="d"
                :value="d"
              >
                {{ d }}
              </option>
            </select>
          </div>
        </div>

        <!-- RIGHT : RINGKASAN -->
        <div class="card summary-card">
          <h3>Ringkasan VPS</h3>

          <ul class="spec-list">
            <li><span>CPU</span><strong>{{ cpu }} Core</strong></li>
            <li><span>RAM</span><strong>{{ ram }} GB</strong></li>
            <li><span>Storage</span><strong>{{ ssd }} GB NVMe</strong></li>
            <li><span>OS</span><strong>{{ osType }} - {{ osDetail }}</strong></li>
          </ul>

          <div class="price-box">
            <p>Total Harga / Bulan</p>

            <!-- Harga Coret -->
            <h4
              v-if="currentOption.hargaDiskon > 0"
              class="price-old"
            >
              Rp {{ currentOption.hargaNormal.toLocaleString('id-ID') }}
            </h4>

            <!-- Harga Aktif -->
            <h2>
              Rp {{ displayPrice.toLocaleString('id-ID') }}
            </h2>

            <!-- Info Diskon -->
            <p
              v-if="currentOption.hargaDiskon > 0"
              class="discount-info"
            >
              🎉 Diskon pembelian pertama<br>
              (akan diverifikasi oleh admin)
            </p>
          </div>

          <!-- WARNING -->
          <div v-if="displayPrice > 500000" class="warning">
            ⚠ Harga termasuk tinggi.Pastikan spesifikasi sudah sesuai sebelum melanjutkan.
          </div>

          <div class="benefit">
            <p>✔ Aktivasi 20–30 menit</p>
            <p>✔ Full root / admin access</p>
            <p>✔ Harga sudah Final termasuk PPN 11%</p>
            <p>✔ Support 24/6</p>
          </div>

          <button class="btn-order" @click="orderWA">
            Pesan Sekarang via WhatsApp
          </button>

          <p class="note">
            *Diskon berlaku untuk pelanggan baru dan dikonfirmasi manual
          </p>
          <p class="note">
            *Pastikan konfirmasi kembali untuk ketersedian VPS dan harga yang dijual kepada CS
          </p>
        </div>

      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed, watch } from 'vue'

/* =====================
   DATA VPS (DARI EXCEL)
   ===================== */
const vpsData = [
  {
    cpu: 1,
    options: [
      {
        ram: 1,
        ssd: 20,
        os: {
          Linux: ['Ubuntu 22.04', 'Debian 11','Debian 12', 'Alma Linux', 'Centos'],
        },
        hargaNormal: 67000,
        hargaDiskon: 38000
      },
      {
        ram: 1,
        ssd: 25,
        os: {
          Linux: ['Ubuntu 22.04', 'Debian 11','Debian 12', 'Alma Linux', 'Centos'],
        },
        hargaNormal: 86000,
        hargaDiskon: 0
      },
      {
        ram: 1,
        ssd: 20,
        os: {
          Linux: ['Ubuntu 22.04', 'Debian 11','Debian 12', 'Alma Linux', 'Centos'],
        },
        hargaNormal: 58500,
        hargaDiskon: 0
      },
      {
        ram: 2,
        ssd: 30,
        os: {
          // Linux: ['Ubuntu 22.04', 'Debian 11','Debian 12', 'Alma Linux', 'Centos'],
          Windows: ['Windows Server 2019', 'Windows Server 2022'],
        },
        hargaNormal: 170000,
        hargaDiskon: 0
      },
      {
        ram: 2,
        ssd: 40,
        os: {
          Linux: ['Ubuntu 22.04', 'Debian 11','Debian 12', 'Alma Linux', 'Centos'],
        },
        hargaNormal: 130000,
        hargaDiskon: 72000
      }
    ]
  },
  {
    cpu: 2,
    options: [
      {
        ram: 1,
        ssd: 30,
        os: {
          Linux: ['Ubuntu 22.04', 'Debian 11','Debian 12', 'Alma Linux', 'Centos'],
        },
        hargaNormal: 115000,
        hargaDiskon: 0
      },
      {
        ram: 2,
        ssd: 40,
        os: {
          Linux: ['Ubuntu 22.04', 'Debian 11','Debian 12', 'Alma Linux', 'Centos'],
        },
        hargaNormal: 120000,
        hargaDiskon: 0
      },
      {
        ram: 4,
        ssd: 80,
        os: {
          Linux: ['Ubuntu 22.04', 'Debian 11','Debian 12', 'Alma Linux', 'Centos'],
        },
        hargaNormal: 265000,
        hargaDiskon: 0
      },
      {
        ram: 4,
        ssd: 50,
        os: {
          // Linux: ['Ubuntu 22.04', 'Debian 11','Debian 12', 'Alma Linux', 'Centos'],
          Windows: ['Windows Server 2019', 'Windows Server 2022'],
        },
        hargaNormal: 227000,
        hargaDiskon: 0
      },
            {
        ram: 4,
        ssd: 60,
        os: {
          Linux: ['Ubuntu 22.04', 'Debian 11','Debian 12', 'Alma Linux', 'Centos'],
        },
        hargaNormal: 173000,
        hargaDiskon: 0
      },
      // {
      //   ram: 4,
      //   ssd: 80,
      //   os: {
      //     Linux: ['Ubuntu 22.04'],
      //     Windows: ['Windows Server 2019']
      //   },
      //   hargaNormal: 420000,
      //   hargaDiskon: 0
      // }
    ]
  },
  {
    cpu: 4,
    options: [
      {
        ram: 4,
        ssd: 80,
        os: {
          Linux: ['Ubuntu 22.04', 'Debian 11','Debian 12', 'Alma Linux', 'Centos'],
        },
        hargaNormal: 228500,
        hargaDiskon: 0
      },
      {
        ram: 6,
        ssd: 80,
        os: {
          // Linux: ['Ubuntu 22.04', 'Debian 11','Debian 12', 'Alma Linux', 'Centos'],
          Windows: ['Windows Server 2019', 'Windows Server 2022'],
        },
        hargaNormal: 339500,
        hargaDiskon: 0
      },
      {
        ram: 8,
        ssd: 160,
        os: {
          Linux: ['Ubuntu 22.04', 'Debian 11','Debian 12', 'Alma Linux', 'Centos'],
          // Windows: ['Windows Server 2022']
        },
        hargaNormal: 540000,
        hargaDiskon: 291000
      },
      {
        ram: 8,
        ssd: 100,
        os: {
          Linux: ['Ubuntu 22.04', 'Debian 11','Debian 12', 'Alma Linux', 'Centos'],
          // Windows: ['Windows Server 2022']
        },
        hargaNormal: 339500,
        hargaDiskon: 0
      }
    ]
  },
    {
    cpu: 6,
    options: [
      {
        ram: 12,
        ssd: 100,
        os: {
          // Linux: ['Ubuntu 22.04', 'Debian 11','Debian 12', 'Alma Linux', 'Centos'],
          Windows: ['Windows Server 2019', 'Windows Server 2022'],
        },
        hargaNormal: 618500,
        hargaDiskon: 0
      }
    ]
  },
  {
    cpu: 8,
    options: [
      {
        ram: 16,
        ssd: 150,
        os: {
          Windows: ['Windows Server 2019', 'Windows Server 2022'],
          // Windows: ['Windows Server 2022']
        },
        hargaNormal: 1112000,
        hargaDiskon: 0
      },
      {
        ram: 16,
        ssd: 200,
        os: {
          Linux: ['Ubuntu 22.04', 'Debian 11','Debian 12', 'Alma Linux', 'Centos'],
          // Windows: ['Windows Server 2022']
        },
        hargaNormal: 843500,
        hargaDiskon: 0
      },
      {
        ram: 16,
        ssd: 300,
        os: {
          Linux: ['Ubuntu 22.04', 'Debian 11','Debian 12', 'Alma Linux', 'Centos'],
          // Windows: ['Windows Server 2022']
        },
        hargaNormal: 1010000,
        hargaDiskon: 549000
      },
      {
        ram: 12,
        ssd: 150,
        os: {
          Linux: ['Ubuntu 22.04', 'Debian 11','Debian 12', 'Alma Linux', 'Centos'],
          // Windows: ['Windows Server 2022']
        },
        hargaNormal: 0,
        hargaDiskon: 566000
      },
      {
        ram: 32,
        ssd: 600,
        os: {
          Linux: ['Ubuntu 22.04', 'Debian 11','Debian 12', 'Alma Linux', 'Centos'],
          // Windows: ['Windows Server 2022']
        },
        hargaNormal: 0,
        hargaDiskon: 2010000
      }
    ]
  },
  {
    cpu: 12,
    options: [
      {
        ram: 64,
        ssd: 800,
        os: {
          Linux: ['Ubuntu 22.04', 'Debian 11','Debian 12', 'Alma Linux', 'Centos'],
          // Windows: ['Windows Server 2022']
        },
        hargaNormal: 2790000,
        hargaDiskon: 0
      }
    ]
  },
  {
    cpu: 20,
    options: [
      {
        ram: 128,
        ssd: 1000,
        os: {
          Linux: ['Ubuntu 22.04', 'Debian 11','Debian 12', 'Alma Linux', 'Centos'],
          // Windows: ['Windows Server 2022']
        },
        hargaNormal: 3910000,
        hargaDiskon: 0
      }
    ]
  },
]

/* =====================
   STATE
   ===================== */
const cpu = ref(vpsData[0].cpu)
const ram = ref(vpsData[0].options[0].ram)
const ssd = ref(vpsData[0].options[0].ssd)
const osType = ref('Linux')
const osDetail = ref(vpsData[0].options[0].os.Linux[0])

/* =====================
   COMPUTED
   ===================== */
const cpuList = computed(() => vpsData.map(v => v.cpu))

const currentCPU = computed(() =>
  vpsData.find(v => v.cpu === cpu.value)
)

const optionList = computed(() => currentCPU.value.options)

const ramList = computed(() =>
  [...new Set(optionList.value.map(o => o.ram))]
)

const ssdList = computed(() =>
  optionList.value
    .filter(o => o.ram === ram.value)
    .map(o => o.ssd)
)

const currentOption = computed(() =>
  optionList.value.find(
    o => o.ram === ram.value && o.ssd === ssd.value
  )
)

const osTypeList = computed(() =>
  Object.keys(currentOption.value.os)
)

const osDetailList = computed(() =>
  currentOption.value.os[osType.value]
)

const displayPrice = computed(() =>
  currentOption.value.hargaDiskon > 0
    ? currentOption.value.hargaDiskon
    : currentOption.value.hargaNormal
)

/* =====================
   WATCH
   ===================== */
watch(cpu, () => {
  ram.value = ramList.value[0]
  ssd.value = ssdList.value[0]
  osType.value = osTypeList.value[0]
  osDetail.value = osDetailList.value[0]
})

watch(ram, () => {
  ssd.value = ssdList.value[0]
})

watch(osType, () => {
  osDetail.value = osDetailList.value[0]
})

/* =====================
   ORDER WHATSAPP
   ===================== */
const orderWA = () => {
  if (displayPrice.value > 800000) {
    const ok = confirm(
      'Harga VPS termasuk tinggi.\n' +
      'Apakah Anda yakin ingin melanjutkan?'
    )
    if (!ok) return
  }

  const msg = `
Halo Admin PayaNet,
Saya ingin memesan VPS:

CPU : ${cpu.value} Core
RAM : ${ram.value} GB
SSD : ${ssd.value} GB
OS  : ${osType.value} - ${osDetail.value}

Harga : Rp ${displayPrice.value.toLocaleString('id-ID')} / bulan

Mohon konfirmasi ketersediaan & diskon pembelian pertama.
`.trim()

  window.open(
    `https://wa.me/62895405501970?text=${encodeURIComponent(msg)}`,
    '_blank'
  )
}
</script>

<style scoped>
.vps-grid{display:grid;grid-template-columns:1.2fr 1fr;gap:32px}
.form-group{margin-bottom:18px}
select{width:100%;padding:12px;border-radius:14px;border:1px solid #cbd5f5}
.spec-list{list-style:none;padding:0}
.spec-list li{display:flex;justify-content:space-between;padding:10px 0}
.price-old{text-decoration:line-through;color:#94a3b8}
.discount-info{font-size:13px;color:#2563eb}
.warning{color:#dc2626;font-size:14px;margin-bottom:12px}
.btn-order{width:100%;padding:16px;border-radius:18px;border:none;background:#2563eb;color:white;font-weight:600}
.card{padding:24px;border-radius:20px}
.price-box{text-align:center;margin:24px 0}
.price-box h2{font-size:32px}
.benefit p{font-size:14px;margin:6px 0}
.note{font-size:12px;color:#64748b;text-align:center}
@media(max-width:1024px){.vps-grid{grid-template-columns:1fr}}
</style>
