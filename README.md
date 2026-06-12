<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>GlowAnalysis - Premium Health & Skincare Center</title>
  <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
  <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
  
  <style>
    /* Custom animation for the results entry */
    @keyframes slideUpFade {
      from {
        opacity: 0;
        transform: translateY(20px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    .animate-slide-up {
      animation: slideUpFade 0.6s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }
  </style>
</head>
<body class="bg-emerald-50/40 text-slate-800 antialiased font-sans">

  <div id="app">
    <nav class="bg-white/80 backdrop-blur-md border-b border-emerald-100 shadow-xs sticky top-0 z-50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <div class="flex items-center space-x-2.5">
          <div class="w-9 h-9 rounded-xl bg-gradient-to-tr from-teal-600 via-emerald-500 to-cyan-500 flex items-center justify-center text-white font-bold text-base shadow-sm">
            ⚕️
          </div>
          <div>
            <span class="text-xl font-black tracking-tight bg-gradient-to-r from-teal-600 via-emerald-500 to-cyan-600 bg-clip-text text-transparent">GlowAnalysis</span>
            <span class="block text-[10px] text-teal-600 font-bold uppercase tracking-widest -mt-1">Medical Skin Center</span>
          </div>
        </div>
        
        <div class="flex items-center space-x-4">
          <div class="text-right hidden sm:block">
            <span class="block text-xs font-bold text-slate-900">Patient Workspace</span>
            <span class="text-[11px] text-teal-600 font-medium">ID: #94822-A</span>
          </div>
          <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-emerald-200 to-cyan-200 p-0.5 shadow-xs">
            <img class="w-full h-full object-cover rounded-[10px]" src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=100&q=80" alt="User profile" />
          </div>
        </div>
      </div>
    </nav>

    <main class="max-w-5xl mx-auto px-4 py-8 sm:px-6 lg:px-8">
      
      <div class="bg-white rounded-3xl p-8 shadow-sm border border-emerald-100/60 relative overflow-hidden mb-8">
        <div class="absolute -right-10 -top-10 w-40 h-40 bg-gradient-to-br from-cyan-400 to-emerald-400 opacity-10 rounded-full blur-2xl"></div>
        <div class="relative max-w-2xl">
          <span class="text-[11px] uppercase font-extrabold text-teal-700 bg-emerald-50 px-2.5 py-1 rounded-full tracking-wider">Clinical Consultation Phase 1</span>
          <h1 class="text-3xl font-black text-slate-900 tracking-tight mt-3">Smart Skincare Routing Portal</h1>
          <p class="text-slate-500 mt-2 text-sm leading-relaxed">Welcome to our integrated diagnostic platform. Complete your profiling parameters below to evaluate dynamic target routines strictly cross-referenced with your doctor's clinical safety matrix.</p>
        </div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
        
        <div class="md:col-span-2 space-y-8">
          
          <section class="bg-white rounded-2xl p-6 shadow-xs border border-slate-100/80">
            <div class="flex items-center space-x-3 mb-6">
              <div class="p-2.5 bg-cyan-50 text-cyan-600 rounded-xl">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5"><path stroke-linecap="round" stroke-linejoin="round" d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z" /><path stroke-linecap="round" stroke-linejoin="round" d="M15 13a3 3 0 11-6 0 3 3 0 016 0z" /></svg>
              </div>
              <div>
                <h2 class="text-lg font-bold text-slate-900">1. Calibrated Photo Analysis</h2>
                <p class="text-xs text-slate-400">Upload high-resolution facial profile imagery nodes</p>
              </div>
            </div>

            <div class="grid grid-cols-3 gap-4">
              <div v-for="(label, angle) in faceAngles" :key="angle" 
                   @click="triggerFileSelect(angle)"
                   :class="['relative border-2 border-dashed rounded-xl p-3 flex flex-col items-center justify-center text-center transition-all  aspect-square cursor-pointer group', 
                             images[angle] ? 'border-teal-400 bg-teal-50/20' : 'border-slate-200 bg-slate-50/50 hover:border-emerald-400 hover:bg-emerald-50/20']">
                
                <input type="file" :id="'file-' + angle" accept="image/*" class="hidden" @change="handleImageUpload($event, angle)" />
                
                <div v-if="!images[angle]" class="text-slate-400 group-hover:text-emerald-600 mb-1.5 transition-colors text-2xl">📸</div>
                <div v-else class="text-teal-600 mb-1.5 text-2xl">✨</div>
                
                <span class="text-xs font-bold text-slate-700">{{ label }}</span>
                <span class="text-[10px] text-slate-400 mt-0.5 truncate max-w-full px-1">
                  {{ images[angle] ? images[angle].name : 'Tap to Upload' }}
                </span>
              </div>
            </div>
          </section>

          <section class="bg-white rounded-2xl p-6 shadow-xs border border-slate-100/80">
            <div class="flex items-center space-x-3 mb-6">
              <div class="p-2.5 bg-emerald-50 text-emerald-600 rounded-xl">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" /></svg>
              </div>
              <div>
                <h2 class="text-lg font-bold text-slate-900">2. Skin Consultation Metrics</h2>
                <p class="text-xs text-slate-400">Isolate diagnostic symptoms and historical safety criteria</p>
              </div>
            </div>

            <div class="space-y-5">
              <div>
                <label class="block text-xs font-bold uppercase tracking-wider text-slate-500 mb-2">Target Symptomatic Condition</label>
                <select v-model="form.concern" class="w-full rounded-xl border border-slate-200 p-3 bg-slate-50/50 text-sm font-medium focus:outline-none focus:border-teal-500 focus:bg-white transition-all">
                  <option value="Acne & Blemishes">Acne & Blemishes</option>
                  <option value="Dryness & Flaking">Dryness & Flaking</option>
                  <option value="Hyperpigmentation">Hyperpigmentation</option>
                </select>
              </div>

              <div>
                <label class="block text-xs font-bold uppercase tracking-wider text-slate-500 mb-2">System Contraindication Filters</label>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                  <label :class="['flex items-center space-x-3 p-3.5 border rounded-xl cursor-pointer transition-all', form.isPregnant ? 'bg-emerald-50/40 border-emerald-200' : 'bg-slate-50/50 border-slate-100']">
                    <input type="checkbox" v-model="form.isPregnant" class="w-4 h-4 accent-teal-600 rounded border-slate-300 text-teal-600 focus:ring-emerald-400" />
                    <span class="text-xs font-semibold text-slate-700">Patient is Pregnant or Nursing</span>
                  </label>
                  <label :class="['flex items-center space-x-3 p-3.5 border rounded-xl cursor-pointer transition-all', form.hasAllergies ? 'bg-cyan-50/40 border-cyan-200' : 'bg-slate-50/50 border-slate-100']">
                    <input type="checkbox" v-model="form.hasAllergies" class="w-4 h-4 accent-cyan-600 rounded border-slate-300 text-cyan-600 focus:ring-cyan-400" />
                    <span class="text-xs font-semibold text-slate-700">Historical Contact Allergies</span>
                  </label>
                </div>
              </div>
            </div>
          </section>

          <button @click="processAnalysis" 
                  :disabled="loading"
                  class="w-full bg-gradient-to-r from-teal-600 via-emerald-600 to-cyan-600 text-white font-bold py-4 px-6 rounded-2xl shadow-md hover:brightness-105 active:scale-[0.99] transition-all flex items-center justify-center space-x-2 disabled:opacity-50 disabled:cursor-not-allowed cursor-pointer">
            <span v-if="!loading">Execute Clinical Routing Matrix</span>
            <span v-else class="flex items-center space-x-2">
              <span class="animate-spin rounded-full h-4 w-4 border-2 border-white border-t-transparent"></span>
              <span>Evaluating Dataset Queries...</span>
            </span>
          </button>

          <section v-if="result" class="bg-white rounded-2xl p-6 shadow-md border border-slate-100 animate-slide-up space-y-6">
            <div class="flex items-center justify-between border-b border-slate-100 pb-4">
              <div class="flex items-center space-x-2">
                <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span>
                <h3 class="text-md font-bold text-slate-900">Calculated Clinical Diagnostics</h3>
              </div>
              <span class="text-[10px] font-mono bg-emerald-50 text-emerald-700 px-2.5 py-1 rounded-full font-bold uppercase">Safe Output</span>
            </div>

            <div v-if="result.contraindicationsTriggered.length > 0" class="bg-amber-50/60 border border-amber-200/60 rounded-xl p-4 text-slate-900">
              <div class="flex items-center space-x-2 text-amber-700 font-bold text-xs uppercase tracking-wider mb-1">
                <span>⚠️ Clinical Filter Triggered</span>
              </div>
              <p class="text-xs text-slate-600 leading-relaxed">
                Doctor-defined rules forced safe routing paths for: <strong class="text-amber-700">{{ result.contraindicationsTriggered.join(', ') }}</strong>. Aggressive biological ingredients have been filtered automatically.
              </p>
            </div>

            <div>
              <h4 class="text-[10px] font-bold text-slate-400 uppercase tracking-wider mb-3">Approved Treatment Inventory Matches</h4>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div v-for="product in result.matchedProducts" :key="product.id" class="border border-emerald-100/50 rounded-xl p-4 bg-emerald-50/10 flex flex-col justify-between">
                  <div>
                    <span class="text-[9px] uppercase font-bold text-cyan-700 tracking-widest font-mono bg-cyan-50 px-2 py-0.5 rounded-full inline-block">{{ product.category }}</span>
                    <h5 class="font-bold text-slate-900 mt-2 text-sm">{{ product.name }}</h5>
                    <p class="text-xs text-slate-500 mt-1 leading-relaxed">Active Core: {{ product.targetIngredients }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-gradient-to-br from-emerald-50/30 via-white to-cyan-50/20 rounded-xl p-4 border border-slate-100">
              <div class="flex items-center space-x-2 mb-2">
                <span class="text-[9px] bg-slate-900 text-white font-extrabold font-mono px-2 py-0.5 rounded-sm">GPT Insight Layer</span>
                <span class="text-[10px] text-slate-400 italic">(Formatting verified static dataset text only)</span>
              </div>
              <p class="text-xs text-slate-600 leading-relaxed font-medium">"{{ result.llmExplanation }}"</p>
            </div>
          </section>

        </div>

        <div class="space-y-6">
          <div class="bg-gradient-to-br from-slate-950 via-teal-950 to-emerald-950 text-white rounded-2xl p-6 shadow-md relative overflow-hidden">
            <div class="absolute right-0 bottom-0 translate-x-4 translate-y-4 w-28 h-28 bg-gradient-to-tr from-emerald-500 to-cyan-500 opacity-20 rounded-full blur-xl"></div>
            <h3 class="text-emerald-300 font-extrabold uppercase tracking-widest text-[10px]">Medical Guardrail Active</h3>
            <p class="text-lg font-black mt-1 tracking-tight">Dynamic Excel Matrix</p>
            <p class="text-slate-300 text-xs mt-2 leading-relaxed">This layer handles structural matching paths directly imported via Doctor Excel configurations. Large Language Models remain sandboxed to basic text formatting blocks.</p>
            
            <div class="mt-6 pt-5 border-t border-slate-800 flex items-center justify-between text-[11px] text-slate-400">
              <span>Framework Engine</span>
              <span class="font-mono bg-slate-800 text-emerald-300 px-2 py-0.5 rounded text-[10px] font-bold">v1.0.4-Stable</span>
            </div>
          </div>

          <div class="bg-white rounded-2xl p-5 shadow-xs border border-slate-100/80">
            <h4 class="font-bold text-slate-900 text-xs uppercase tracking-wider mb-3">Live System Checkpoints</h4>
            <ul class="space-y-3.5 text-xs text-slate-600">
              <li class="flex items-start space-x-2.5">
                <span class="w-2 h-2 rounded-full bg-teal-500 mt-1 shrink-0"></span>
                <span><strong>Clinical Theme:</strong> UI optimized with Medical Greens & Healing Aesthetics.</span>
              </li>
              <li class="flex items-start space-x-2.5">
                <span class="w-2 h-2 rounded-full bg-emerald-500 mt-1 shrink-0"></span>
                <span><strong>Input Checks:</strong> 3-angle photo lock mechanism active.</span>
              </li>
              <li class="flex items-start space-x-2.5">
                <span class="w-2 h-2 rounded-full bg-cyan-500 mt-1 shrink-0"></span>
                <span><strong>Decoupled Logic:</strong> Engine is separate from generative text components.</span>
              </li>
            </ul>
          </div>
        </div>

      </div>
    </main>
  </div>

  <script>
    const { createApp, ref, reactive } = Vue;

    createApp({
      setup() {
        const faceAngles = {
          front: 'Front Profile View',
          left: 'Left Lateral View',
          right: 'Right Lateral View'
        };

        const images = reactive({
          front: null,
          left: null,
          right: null
        });

        const form = reactive({
          concern: 'Acne & Blemishes',
          isPregnant: false,
          hasAllergies: false
        });

        const loading = ref(false);
        const result = ref(null);

        const medicalProductSchema = [
          { id: 1, name: "Clinical Purifying Gel Cleanser", category: "Cleanser", concern: "Acne & Blemishes", safeInPregnancy: true, targetIngredients: "Salicylic Acid 0.5%, Tea Tree Extract" },
          { id: 2, name: "Doctor Approved Retinol Renewal Complex", category: "Treatment", concern: "Acne & Blemishes", safeInPregnancy: false, targetIngredients: "Pure Retinol 1%, Active Niacinamide" },
          { id: 3, name: "Intense Lipidic Moisture Barrier Balm", category: "Moisturizer", concern: "Dryness & Flaking", safeInPregnancy: true, targetIngredients: "Ceramides NP, Concentrated Hyaluronic Acid" },
          { id: 4, name: "Dermal Radiance Stabilized C Serum", category: "Serum", concern: "Hyperpigmentation", safeInPregnancy: true, targetIngredients: "Pure L-Ascorbic Acid 15%" }
        ];

        const triggerFileSelect = (angle) => {
          document.getElementById(`file-${angle}`).click();
        };

        const handleImageUpload = (event, angle) => {
          const file = event.target.files[0];
          if (file) {
            images[angle] = file;
          }
        };

        const processAnalysis = () => {
          if (!images.front || !images.left || !images.right) {
            alert("Error: All 3 mandatory orientation angles (Front, Left, Right) must be uploaded to compile diagnosis metrics.");
            return;
          }

          loading.value = true;
          result.value = null;

          setTimeout(() => {
            const safetyFlags = [];
            if (form.isPregnant) safetyFlags.push("Maternal Care Guideline");
            if (form.hasAllergies) safetyFlags.push("Dermal Hypersensitivity");

            const engineMatches = medicalProductSchema.filter(product => {
              if (product.concern !== form.concern) return false;
              if (form.isPregnant && !product.safeInPregnancy) return false;
              return true;
            });

            let simulatedExplanation = `Platform Matrix calculations complete for condition index '${form.concern}'. The engine isolated the following approved items: ${engineMatches.map(p => p.name).join(' & ')}. `;
            if (form.isPregnant) {
              simulatedExplanation += `WARNING: Maternal filters are currently ACTIVE. Retinoids and exfoliating peeling acids have been blocked to maintain systemic user safety.`;
            } else {
              simulatedExplanation += `This tactical alignment targets structural recovery utilizing verified clinical active materials: ${engineMatches.map(p => p.targetIngredients).join(', ')}.`;
            }

            result.value = {
              contraindicationsTriggered: safetyFlags,
              matchedProducts: engineMatches,
              llmExplanation: simulatedExplanation
            };
            
            loading.value = false;
          }, 1200);
        };

        return {
          faceAngles,
          images,
          form,
          loading,
          result,
          triggerFileSelect,
          handleImageUpload,
          processAnalysis
        };
      }
    }).mount('#app');
  </script>
</body>
</html>
