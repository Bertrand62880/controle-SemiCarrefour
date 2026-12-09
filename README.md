[index.html](https://github.com/user-attachments/files/36102233/index.html)
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>Rapport de Contrôle Semi-Remorque — Vendin1-2 / Brebieres / Billy / Aire </title>
  <!-- Tailwind CSS pour une mise en page mobile moderne et réactive -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Police Inter pour une lisibilité optimale sur le terrain -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Inter', sans-serif;
      background-color: #f1f5f9;
      color: #0f172a;
      -webkit-tap-highlight-color: transparent;
    }

    /* Empêcher le défilement de la page lors du dessin tactile sur les canvas */
    canvas.touch-canvas {
      touch-action: none;
      cursor: crosshair;
    }

    /* Animations fluides pour l'ouverture des panneaux d'anomalies */
    .anomaly-panel {
      transition: all 0.25s ease-in-out;
    }

    /* Styles d'impression A4 propres pour l'export PDF */
    @media print {
      body {
        background-color: #ffffff !important;
        color: #000000 !important;
        padding: 0 !important;
        margin: 0 !important;
      }
      .no-print {
        display: none !important;
      }
      #report-modal {
        position: static !important;
        background: #ffffff !important;
        padding: 0 !important;
        overflow: visible !important;
        display: block !important;
      }
      #report-printable-area {
        box-shadow: none !important;
        border: none !important;
        max-width: 100% !important;
        width: 100% !important;
        padding: 10mm !important;
        margin: 0 !important;
      }
      .page-break-inside-avoid {
        break-inside: avoid;
        page-break-inside: avoid;
      }
    }
  </style>
</head>
<body class="pb-12">

  <!-- En-tête fixe avec barre de progression -->
  <header class="sticky top-0 z-30 bg-slate-900 text-white shadow-md no-print">
    <div class="max-w-3xl mx-auto px-4 py-3 flex items-center justify-between gap-2">
      <div>
        <h1 class="text-base sm:text-lg font-extrabold tracking-tight leading-tight">
          RAPPORT DE CONTRÔLE SEMI
        </h1>
        <p class="text-xs text-slate-300 font-medium">Site logistique Vendin / Vendin 2</p>
      </div>
      <div class="flex items-center gap-2">
        <button type="button" onclick="openHistoryModal()" class="px-3 py-2 bg-slate-800 hover:bg-slate-700 text-slate-200 rounded-xl text-xs font-semibold border border-slate-700 flex items-center gap-1.5 transition">
          <svg class="w-4 h-4 text-amber-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/>
          </svg>
          <span>Historique (<span id="history-count">0</span>)</span>
        </button>
      </div>
    </div>
    <!-- Barre de progression des 11 points -->
    <div class="bg-slate-800 px-4 py-2 border-t border-slate-700">
      <div class="max-w-3xl mx-auto flex items-center justify-between gap-3">
        <div class="flex-1 bg-slate-700 rounded-full h-2.5 overflow-hidden">
          <div id="progress-bar" class="bg-emerald-500 h-2.5 rounded-full transition-all duration-300" style="width: 0%"></div>
        </div>
        <span id="progress-text" class="text-xs font-bold text-emerald-400 whitespace-nowrap">0 / 11 vérifiés</span>
      </div>
    </div>
  </header>

  <!-- Conteneur principal du formulaire -->
  <main class="max-w-3xl mx-auto px-3 sm:px-4 pt-4 space-y-5 no-print">

    <!-- Boîte de notification / erreur personnalisée (remplace alert()) -->
    <div id="toast-box" class="hidden fixed bottom-4 left-4 right-4 z-50 max-w-md mx-auto bg-slate-900 text-white px-4 py-3.5 rounded-2xl shadow-2xl border border-slate-700 flex items-start gap-3">
      <div id="toast-icon" class="mt-0.5 text-rose-400">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"/></svg>
      </div>
      <div class="flex-1 text-sm font-medium" id="toast-message"></div>
      <button type="button" onclick="hideToast()" class="text-slate-400 hover:text-white p-1">✕</button>
    </div>

    <!-- SECTION 1 : IDENTIFICATION DU DÉPART -->
    <section class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 sm:p-5 space-y-4">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3">
        <div class="flex items-center gap-2">
          <span class="w-7 h-7 rounded-lg bg-blue-600 text-white font-bold text-sm flex items-center justify-center">1</span>
          <h2 class="text-base sm:text-lg font-bold text-slate-900">Identification du départ</h2>
        </div>
        <span class="text-xs font-semibold text-rose-600 bg-rose-50 px-2.5 py-1 rounded-full">* Champs requis</span>
      </div>

      <!-- Sélecteur tactile Entrepôt -->
      <div>
        <label class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-2">Entrepôt *</label>
        <div class="grid grid-cols-2 gap-3">
          <button type="button" id="btn-vendin-1" onclick="selectEntrepot('VENDIN')"
            class="entrepot-btn py-3.5 px-4 rounded-xl font-extrabold text-sm sm:text-base border-2 border-blue-600 bg-blue-600 text-white shadow-sm transition flex items-center justify-center gap-2">
            <span>VENDIN</span>
          </button>
          <button type="button" id="btn-vendin-2" onclick="selectEntrepot('VENDIN 2')"
            class="entrepot-btn py-3.5 px-4 rounded-xl font-extrabold text-sm sm:text-base border-2 border-slate-200 bg-slate-50 text-slate-700 hover:bg-slate-100 transition flex items-center justify-center gap-2">
            <span>VENDIN 2</span>
          </button>
        </div>
        <input type="hidden" id="input-entrepot" value="VENDIN">
      </div>

      <!-- Date & Heure + N° Voyage -->
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
        <div>
          <label for="input-datetime" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">LE (Date et heure) *</label>
          <input type="datetime-local" id="input-datetime" required
            class="w-full px-3.5 py-3 bg-slate-50 border border-slate-300 rounded-xl text-sm font-semibold text-slate-900 focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none">
        </div>
        <div>
          <label for="input-voyage" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">VOYAGE N° *</label>
          <input type="number" inputmode="numeric" id="input-voyage" placeholder="Ex: 21072224" required
            class="w-full px-3.5 py-3 bg-slate-50 border border-slate-300 rounded-xl text-sm font-bold text-slate-900 focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none">
        </div>
      </div>

      <!-- Transporteur + N° Remorque -->
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
        <div>
          <label for="select-transporteur" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">TRANSPORTEUR *</label>
          <select id="select-transporteur" onchange="toggleOtherTransporteur()"
            class="w-full px-3.5 py-3 bg-slate-50 border border-slate-300 rounded-xl text-sm font-bold text-slate-900 focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none">
            <option value="">-- Choisir un transporteur --</option>
            <option value="BLONDEL">BLONDEL</option>
            <option value="JARDEL">JARDEL</option>
            <option value="BRAY">BRAY</option>
            <option value="EVSP">EVSP</option>
            <option value="HEINE">HEINE</option>
            <option value="BTL">BTL</option>
            <option value="JOVENEAUX">JOVENEAUX</option>
            <option value="PERRENOT">PERRENOT</option>
            <option value="MAUFFREY">MAUFFREY</option>
            <option value="JACOT">JACOT</option> 
            <option value="AUTRE">Autre (préciser)...</option>
          </select>
          <input type="text" id="input-transporteur-autre" placeholder="Nom du transporteur"
            oninput="this.value = this.value.toUpperCase()"
            class="hidden mt-2 w-full px-3.5 py-3 bg-amber-50 border border-amber-300 rounded-xl text-sm font-bold text-slate-900 uppercase focus:ring-2 focus:ring-amber-500 outline-none">
        </div>

        <div>
          <label for="input-remorque" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">REMORQUE N° (Plaque) *</label>
          <input type="text" id="input-remorque" placeholder="Ex: ER-892-MC" required
            oninput="this.value = this.value.toUpperCase()"
            class="w-full px-3.5 py-3 bg-slate-50 border border-slate-300 rounded-xl text-base font-extrabold tracking-wider text-slate-900 uppercase focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none">
        </div>
      </div>

      <!-- Nom & Prénom du chauffeur -->
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
        <div>
          <label for="input-nom" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">Nom du chauffeur *</label>
          <input type="text" id="input-nom" placeholder="NOM" required
            oninput="this.value = this.value.toUpperCase()"
            class="w-full px-3.5 py-3 bg-slate-50 border border-slate-300 rounded-xl text-sm font-bold text-slate-900 uppercase focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none">
        </div>
        <div>
          <label for="input-prenom" class="block text-xs font-bold uppercase tracking-wider text-slate-600 mb-1.5">Prénom du chauffeur *</label>
          <input type="text" id="input-prenom" placeholder="Prénom" required
            class="w-full px-3.5 py-3 bg-slate-50 border border-slate-300 rounded-xl text-sm font-semibold text-slate-900 focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none">
        </div>
      </div>
    </section>

    <!-- SECTION 2 : GRILLE DES 11 POINTS DE CONTRÔLE -->
    <section class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 sm:p-5 space-y-4">
      <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 pb-3">
        <div class="flex items-center gap-2">
          <span class="w-7 h-7 rounded-lg bg-blue-600 text-white font-bold text-sm flex items-center justify-center">2</span>
          <div>
            <h2 class="text-base sm:text-lg font-bold text-slate-900">11 Points de contrôle</h2>
            <p class="text-xs text-slate-500">Photo obligatoire dès qu'un défaut (NON) est signalé</p>
          </div>
        </div>
        <button type="button" onclick="markAllOk()"
          class="px-3.5 py-2 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 border border-emerald-200 rounded-xl text-xs font-bold flex items-center gap-1.5 transition active:scale-95">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M5 13l4 4L19 7"/></svg>
          <span>Tout marquer OUI (OK)</span>
        </button>
      </div>

      <!-- Conteneur dynamique des 11 points -->
      <div id="checklist-container" class="space-y-3"></div>
    </section>

    <!-- SECTION 3 : SCHÉMA INTERACTIF DE LA SEMI-REMORQUE -->
    <section class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 sm:p-5 space-y-3">
      <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 pb-3">
        <div class="flex items-center gap-2">
          <span class="w-7 h-7 rounded-lg bg-blue-600 text-white font-bold text-sm flex items-center justify-center">3</span>
          <div>
            <h2 class="text-base sm:text-lg font-bold text-slate-900">Schéma de la semi-remorque</h2>
            <p class="text-xs text-slate-500">Entourez au doigt les griffes, coups ou fissures</p>
          </div>
        </div>
        <!-- Sélecteur couleur de tracé -->
        <div class="flex items-center gap-2 bg-slate-100 p-1 rounded-xl">
          <button type="button" onclick="setSchemaColor('#dc2626')" id="color-red"
            class="w-7 h-7 rounded-lg bg-red-600 ring-2 ring-offset-1 ring-slate-900 transition" title="Rouge (Casse / Coup)"></button>
          <button type="button" onclick="setSchemaColor('#ea580c')" id="color-orange"
            class="w-7 h-7 rounded-lg bg-orange-600 opacity-75 hover:opacity-100 transition" title="Orange (Griffe / Usure)"></button>
        </div>
      </div>

      <!-- Alerte contextuelle si défaut carrosserie / cadre / feux (points 6, 7 ou 9) -->
      <div id="schema-alert" class="hidden bg-amber-50 border-l-4 border-amber-500 p-3 rounded-r-xl flex items-start gap-2.5">
        <svg class="w-5 h-5 text-amber-600 shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.232 5.232l3.536 3.536m-2.036-5.036a2.5 2.5 0 113.536 3.536L6.5 21.036H3v-3.572L16.732 3.732z"/>
        </svg>
        <p class="text-xs font-semibold text-amber-900">
          Défaut signalé sur la carrosserie, le cadre ou les feux : merci d'entourer précisément l'emplacement sur le schéma ci-dessous.
        </p>
      </div>

      <!-- Zone Canvas haute netteté de la semi-remorque -->
      <div class="relative w-full bg-slate-50 border-2 border-slate-300 rounded-xl overflow-hidden">
        <canvas id="trailer-canvas" class="touch-canvas w-full block"></canvas>
      </div>

      <!-- Boutons d'action du schéma -->
      <div class="flex flex-wrap items-center justify-between gap-2 pt-1">
        <button type="button" onclick="undoSchemaStroke()"
          class="px-3.5 py-2.5 bg-slate-100 hover:bg-slate-200 text-slate-700 rounded-xl text-xs font-bold flex items-center gap-1.5 transition">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 10h10a8 8 0 018 8v2M3 10l6 6m-6-6l6-6"/></svg>
          <span>Annuler le dernier trait</span>
        </button>
        <button type="button" onclick="clearSchemaCanvas()"
          class="px-3.5 py-2.5 bg-rose-50 hover:bg-rose-100 text-rose-700 rounded-xl text-xs font-bold flex items-center gap-1.5 transition">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/></svg>
          <span>Effacer le schéma</span>
        </button>
      </div>
    </section>

    <!-- SECTION 4 : ATTESTATION & SIGNATURE TACTILE -->
    <section class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 sm:p-5 space-y-4">
      <div class="flex items-center gap-2 border-b border-slate-100 pb-3">
        <span class="w-7 h-7 rounded-lg bg-blue-600 text-white font-bold text-sm flex items-center justify-center">4</span>
        <h2 class="text-base sm:text-lg font-bold text-slate-900">Signature du chauffeur</h2>
      </div>

      <!-- Case à cocher d'attestation -->
      <label class="flex items-start gap-3 p-3.5 bg-slate-50 border border-slate-200 rounded-xl cursor-pointer select-none">
        <input type="checkbox" id="checkbox-certify" class="w-5 h-5 mt-0.5 text-blue-600 rounded border-slate-300 focus:ring-blue-500">
        <span class="text-sm font-semibold text-slate-800 leading-snug">
          Je certifie avoir effectué le contrôle avant départ et constaté l'état exact de la semi-remorque. *
        </span>
      </label>

      <!-- Pavé de signature -->
      <div>
        <div class="flex items-center justify-between mb-1.5">
          <label class="text-xs font-bold uppercase tracking-wider text-slate-600">Signez au doigt dans le cadre *</label>
          <button type="button" onclick="clearSignature()" class="text-xs font-bold text-rose-600 hover:underline">
            Effacer la signature
          </button>
        </div>
        <div class="relative w-full h-40 bg-slate-50 border-2 border-dashed border-slate-300 rounded-xl overflow-hidden">
          <canvas id="signature-canvas" class="touch-canvas w-full h-full block"></canvas>
          <span id="signature-placeholder" class="pointer-events-none absolute inset-0 flex items-center justify-center text-slate-400 text-sm font-medium">
            Signature du chauffeur ici
          </span>
        </div>
      </div>

      <!-- Bouton principal de validation -->
      <div class="pt-2">
        <button type="button" onclick="validateAndGenerateReport()"
          class="w-full py-4 px-6 bg-blue-600 hover:bg-blue-700 active:scale-[0.99] text-white font-extrabold text-base rounded-2xl shadow-lg shadow-blue-600/25 flex items-center justify-center gap-2.5 transition">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
          <span>VALIDER ET GÉNÉRER LE RAPPORT</span>
        </button>
      </div>
    </section>

  </main>

  <!-- MODALE 1 : RÉCAPITULATIF OFFICIEL & EXPORT PDF / EMAIL -->
  <div id="report-modal" class="hidden fixed inset-0 z-40 bg-slate-900/80 backdrop-blur-sm overflow-y-auto p-2 sm:p-6">
    <div class="max-w-3xl mx-auto space-y-4">
      <!-- Barre d'actions d'export (masquée à l'impression) -->
      <div class="bg-slate-900 text-white p-4 rounded-2xl shadow-xl flex flex-wrap items-center justify-between gap-3 no-print">
        <div>
          <span class="inline-flex items-center gap-1.5 text-xs font-bold text-emerald-400 uppercase tracking-wider">
            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span> Contrôle enregistré
          </span>
          <p id="report-filename-display" class="text-xs sm:text-sm font-mono text-slate-300 mt-0.5 break-all"></p>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <button type="button" onclick="printOrSavePDF()"
            class="px-4 py-2.5 bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-xs sm:text-sm rounded-xl flex items-center gap-2 shadow transition">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z"/></svg>
            <span>Enregistrer en PDF / Imprimer</span>
          </button>
          <button type="button" onclick="sendReportByEmail()"
            class="px-4 py-2.5 bg-blue-600 hover:bg-blue-500 text-white font-bold text-xs sm:text-sm rounded-xl flex items-center gap-2 shadow transition">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/></svg>
            <span>Envoyer par E-mail</span>
          </button>
          <button type="button" onclick="closeReportModal()"
            class="px-3 py-2.5 bg-slate-700 hover:bg-slate-600 text-slate-200 font-bold text-xs sm:text-sm rounded-xl transition">
            Fermer
          </button>
        </div>
      </div>

      <!-- Feuille officielle imprimable A4 -->
      <div id="report-printable-area" class="bg-white rounded-2xl shadow-2xl border border-slate-200 p-5 sm:p-8 space-y-5 text-slate-900">
        <!-- En-tête fiche officielle -->
        <div class="border-b-2 border-slate-900 pb-4 flex flex-wrap items-start justify-between gap-4">
          <div>
            <h2 class="text-xl font-black uppercase tracking-tight">RAPPORT DE CONTRÔLE SEMI-REMORQUE</h2>
            <p class="text-xs font-semibold text-slate-600 mt-0.5">Contrôle contradictoire au départ du site logistique</p>
          </div>
          <div class="text-right">
            <span id="rep-entrepot" class="inline-block px-3 py-1 bg-slate-900 text-white font-black text-sm rounded-lg">VENDIN</span>
            <p id="rep-date" class="text-xs font-bold text-slate-700 mt-1"></p>
          </div>
        </div>

        <!-- Cartouche informations chauffeur & véhicule -->
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 bg-slate-50 p-3.5 rounded-xl border border-slate-200 text-xs">
          <div>
            <span class="block text-slate-500 font-semibold uppercase">Voyage N°</span>
            <span id="rep-voyage" class="font-extrabold text-sm text-slate-900"></span>
          </div>
          <div>
            <span class="block text-slate-500 font-semibold uppercase">Transporteur</span>
            <span id="rep-transporteur" class="font-extrabold text-sm text-slate-900"></span>
          </div>
          <div>
            <span class="block text-slate-500 font-semibold uppercase">Remorque N°</span>
            <span id="rep-remorque" class="font-extrabold text-sm text-slate-900"></span>
          </div>
          <div>
            <span class="block text-slate-500 font-semibold uppercase">Chauffeur</span>
            <span id="rep-chauffeur" class="font-extrabold text-sm text-slate-900"></span>
          </div>
        </div>

        <!-- Tableau récapitulatif des 11 points -->
        <div>
          <h3 class="text-xs font-black uppercase tracking-wider text-slate-700 mb-2">Points de contrôle vérifiés</h3>
          <table class="w-full border-collapse border border-slate-300 text-xs">
            <thead>
              <tr class="bg-slate-100">
                <th class="border border-slate-300 px-2.5 py-2 text-left font-bold">Point de contrôle</th>
                <th class="border border-slate-300 px-2 py-2 text-center font-bold w-16">État</th>
                <th class="border border-slate-300 px-2.5 py-2 text-left font-bold">Anomalies & Observations</th>
              </tr>
            </thead>
            <tbody id="rep-checklist-body"></tbody>
          </table>
        </div>

        <!-- Schéma annoté + Signature côte à côte -->
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 page-break-inside-avoid">
          <div class="sm:col-span-2 border border-slate-300 rounded-xl p-2.5">
            <span class="block text-[11px] font-bold uppercase text-slate-600 mb-1.5">Schéma des impacts / défauts relevés</span>
            <img id="rep-schema-img" alt="Schéma semi-remorque" class="w-full h-auto rounded border border-slate-200">
          </div>
          <div class="border border-slate-300 rounded-xl p-2.5 flex flex-col justify-between">
            <div>
              <span class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Signature du chauffeur</span>
              <p class="text-[10px] text-slate-500 leading-tight">Certifié conforme au départ du site.</p>
            </div>
            <img id="rep-signature-img" alt="Signature chauffeur" class="w-full h-24 object-contain my-2 border-b border-slate-200">
            <span id="rep-sign-date" class="text-[10px] font-mono text-slate-500 text-right"></span>
          </div>
        </div>

        <!-- Galerie des photos justificatives horodatées -->
        <div id="rep-photos-section" class="hidden space-y-2 page-break-inside-avoid">
          <h3 class="text-xs font-black uppercase tracking-wider text-rose-700">Preuves photographiques des anomalies relevées</h3>
          <div id="rep-photos-grid" class="grid grid-cols-2 sm:grid-cols-3 gap-3"></div>
        </div>

        <!-- Bouton Nouveau Contrôle (masqué à l'impression) -->
        <div class="pt-4 border-t border-slate-200 flex justify-end no-print">
          <button type="button" onclick="resetForNewInspection()"
            class="px-5 py-3 bg-slate-900 hover:bg-slate-800 text-white font-bold text-xs sm:text-sm rounded-xl transition">
            + Démarrer un nouveau contrôle
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- MODALE 2 : HISTORIQUE LOCAL DES CONTRÔLES -->
  <div id="history-modal" class="hidden fixed inset-0 z-40 bg-slate-900/80 backdrop-blur-sm overflow-y-auto p-3 sm:p-6 no-print">
    <div class="max-w-2xl mx-auto bg-white rounded-2xl shadow-2xl border border-slate-200 overflow-hidden">
      <div class="bg-slate-900 text-white px-5 py-4 flex items-center justify-between">
        <div>
          <h3 class="font-bold text-base">Historique local sur ce téléphone</h3>
          <p class="text-xs text-slate-400">Les 15 derniers rapports sauvegardés hors-ligne</p>
        </div>
        <button type="button" onclick="closeHistoryModal()" class="p-2 text-slate-400 hover:text-white">✕</button>
      </div>
      <div id="history-list" class="p-4 space-y-2.5 max-h-[70vh] overflow-y-auto"></div>
    </div>
  </div>

  <script>
    /*************************************************************************
     * 1. DONNÉES DE CONFIGURATION DES 11 POINTS DE CONTRÔLE (VENDIN / VENDIN 2)
     *************************************************************************/
    const CHECKLIST_ITEMS = [
      {
        id: 1,
        label: "Pneumatique",
        tags: ["Usure prononcée", "Coup ou entaille", "Hernie", "Sous-gonflage", "Autre"]
      },
      {
        id: 2,
        label: "Hayon + Télécommande",
        tags: ["Pas de télécommande", "Télécommande HS", "Hayon bloqué", "Autre"]
      },
      {
        id: 3,
        label: "Extincteur dans son coffre",
        tags: ["Extincteur absent", "Plomb cassé", "Coffre abîmé", "Autre"]
      },
      {
        id: 4,
        label: "Béquille + Manivelle",
        tags: ["Manivelle absente", "Béquille tordue ou bloquée", "Autre"]
      },
      {
        id: 5,
        label: "Documents administratifs",
        tags: ["Carte grise absente", "Attestation assurance absente", "Autre"]
      },
      {
        id: 6,
        label: "Face Gauche + Droite",
        tags: ["Griffes", "Coups", "Bâche craquée", "Autre"],
        requiresSchemaHint: true
      },
      {
        id: 7,
        label: "Cadre avant + Arrière",
        tags: ["Coups", "Porte abîmée ou décalée", "Fermoirs pliés", "Tampons abîmés", "Autre"],
        requiresSchemaHint: true
      },
      {
        id: 8,
        label: "Support de main de frein",
        tags: ["Support arraché", "Support tordu", "Autre"]
      },
      {
        id: 9,
        label: "État des feux (casse)",
        tags: ["Feu fissuré", "Feu cassé", "Ampoule HS", "Autre"],
        requiresSchemaHint: true
      },
      {
        id: 10,
        label: "Plaque d'immatriculation",
        tags: ["Plaque pliée", "Plaque illisible ou absente", "Autre"]
      },
      {
        id: 11,
        label: "Prise de hayon",
        tags: ["Prise cassée", "Prise arrachée", "Autre"]
      }
    ];

    // État applicatif de chaque point de contrôle
    const inspectionState = {};
    CHECKLIST_ITEMS.forEach(item => {
      inspectionState[item.id] = {
        status: null, // 'OUI' | 'NON' | null
        selectedTags: [],
        observation: "",
        photos: [] // [{ dataUrl, timestamp }]
      };
    });

    let lastGeneratedReport = null;

    /*************************************************************************
     * 2. INITIALISATION AU CHARGEMENT DE LA PAGE
     *************************************************************************/
    window.addEventListener('DOMContentLoaded', () => {
      initDateTime();
      renderChecklist();
      initSchemaCanvas();
      initSignatureCanvas();
      updateHistoryBadge();
    });

    // Pré-remplir la date et l'heure actuelles au format datetime-local
    function initDateTime() {
      const now = new Date();
      now.setMinutes(now.getMinutes() - now.getTimezoneOffset());
      document.getElementById('input-datetime').value = now.toISOString().slice(0, 16);
    }

    // Sélection de l'entrepôt (VENDIN / VENDIN 2)
    function selectEntrepot(value) {
      document.getElementById('input-entrepot').value = value;
      const btn1 = document.getElementById('btn-vendin-1');
      const btn2 = document.getElementById('btn-vendin-2');

      if (value === 'VENDIN') {
        btn1.className = "entrepot-btn py-3.5 px-4 rounded-xl font-extrabold text-sm sm:text-base border-2 border-blue-600 bg-blue-600 text-white shadow-sm transition flex items-center justify-center gap-2";
        btn2.className = "entrepot-btn py-3.5 px-4 rounded-xl font-extrabold text-sm sm:text-base border-2 border-slate-200 bg-slate-50 text-slate-700 hover:bg-slate-100 transition flex items-center justify-center gap-2";
      } else {
        btn2.className = "entrepot-btn py-3.5 px-4 rounded-xl font-extrabold text-sm sm:text-base border-2 border-blue-600 bg-blue-600 text-white shadow-sm transition flex items-center justify-center gap-2";
        btn1.className = "entrepot-btn py-3.5 px-4 rounded-xl font-extrabold text-sm sm:text-base border-2 border-slate-200 bg-slate-50 text-slate-700 hover:bg-slate-100 transition flex items-center justify-center gap-2";
      }
    }

    // Afficher/masquer le champ libre si "Autre" est choisi dans les transporteurs
    function toggleOtherTransporteur() {
      const select = document.getElementById('select-transporteur');
      const otherInput = document.getElementById('input-transporteur-autre');
      if (select.value === 'AUTRE') {
        otherInput.classList.remove('hidden');
        otherInput.focus();
      } else {
        otherInput.classList.add('hidden');
        otherInput.value = '';
      }
    }

    /*************************************************************************
     * 3. RENDU ET INTERACTIONS DE LA GRILLE DES 11 POINTS
     *************************************************************************/
    function renderChecklist() {
      const container = document.getElementById('checklist-container');
      container.innerHTML = '';

      CHECKLIST_ITEMS.forEach(item => {
        const state = inspectionState[item.id];
        const isOui = state.status === 'OUI';
        const isNon = state.status === 'NON';

        const card = document.createElement('div');
        card.id = `check-card-${item.id}`;
        card.className = `rounded-xl border-2 p-3.5 transition-all ${
          isNon ? 'border-rose-300 bg-rose-50/40' :
          isOui ? 'border-emerald-200 bg-emerald-50/20' :
          'border-slate-200 bg-white'
        }`;

        card.innerHTML = `
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div class="flex items-start gap-2.5">
              <span class="inline-flex items-center justify-center w-6 h-6 rounded-full text-xs font-extrabold shrink-0 mt-0.5 ${
                isNon ? 'bg-rose-600 text-white' :
                isOui ? 'bg-emerald-600 text-white' :
                'bg-slate-200 text-slate-700'
              }">${item.id}</span>
              <div>
                <h3 class="text-sm sm:text-base font-bold text-slate-900 leading-snug">${item.label}</h3>
                ${isNon ? `<span class="inline-block mt-0.5 text-[11px] font-bold text-rose-600">Anomalie déclarée — Photo obligatoire</span>` : ''}
              </div>
            </div>

            <!-- Boutons tactiles OUI / NON -->
            <div class="grid grid-cols-2 gap-2 sm:w-48 shrink-0">
              <button type="button" onclick="setCheckStatus(${item.id}, 'OUI')"
                class="py-3 px-4 rounded-xl font-extrabold text-sm border-2 transition active:scale-95 flex items-center justify-center gap-1.5 ${
                  isOui
                    ? 'bg-emerald-600 border-emerald-600 text-white shadow-sm'
                    : 'bg-white border-slate-200 text-slate-700 hover:bg-emerald-50 hover:border-emerald-300'
                }">
                <span>OUI</span>
              </button>
              <button type="button" onclick="setCheckStatus(${item.id}, 'NON')"
                class="py-3 px-4 rounded-xl font-extrabold text-sm border-2 transition active:scale-95 flex items-center justify-center gap-1.5 ${
                  isNon
                    ? 'bg-rose-600 border-rose-600 text-white shadow-sm'
                    : 'bg-white border-slate-200 text-slate-700 hover:bg-rose-50 hover:border-rose-300'
                }">
                <span>NON</span>
              </button>
            </div>
          </div>

          <!-- Panneau d'anomalie conditionnel (ouvert uniquement si NON) -->
          <div id="anomaly-panel-${item.id}" class="${isNon ? 'block' : 'hidden'} mt-3.5 pt-3.5 border-t border-rose-200 space-y-3 anomaly-panel">
            <!-- Tags rapides cliquables -->
            <div>
              <span class="block text-xs font-bold text-slate-700 mb-1.5">Sélectionnez le(s) défaut(s) constaté(s) :</span>
              <div class="flex flex-wrap gap-2">
                ${item.tags.map(tag => {
                  const active = state.selectedTags.includes(tag);
                  return `
                    <button type="button" onclick="toggleAnomalyTag(${item.id}, '${tag.replace(/'/g, "\\'")}')"
                      class="px-3 py-2 rounded-lg text-xs font-bold border transition active:scale-95 ${
                        active
                          ? 'bg-rose-600 border-rose-600 text-white shadow-sm'
                          : 'bg-white border-slate-300 text-slate-700 hover:bg-rose-50'
                      }">
                      ${active ? '✓ ' : '+ '}${tag}
                    </button>
                  `;
                }).join('')}
              </div>
            </div>

            <!-- Champ Observations complémentaires -->
            <div>
              <input type="text" placeholder="Observations complémentaires (précisions éventuelles)..."
                value="${escapeHtml(state.observation)}"
                oninput="updateObservation(${item.id}, this.value)"
                class="w-full px-3 py-2.5 bg-white border border-slate-300 rounded-xl text-xs sm:text-sm font-medium text-slate-900 focus:ring-2 focus:ring-rose-500 outline-none">
            </div>

            <!-- Ajout de photo obligatoire -->
            <div class="bg-white p-3 rounded-xl border border-rose-200 space-y-2.5">
              <div class="flex flex-wrap items-center justify-between gap-2">
                <span class="inline-flex items-center gap-1.5 text-xs font-extrabold ${
                  state.photos.length > 0 ? 'text-emerald-700' : 'text-rose-700'
                }">
                  ${
                    state.photos.length > 0
                      ? `✓ ${state.photos.length} photo(s) jointe(s)`
                      : `⚠️ Photo obligatoire manquante`
                  }
                </span>

                <label class="cursor-pointer px-3.5 py-2.5 bg-slate-900 hover:bg-slate-800 active:scale-95 text-white rounded-xl text-xs font-bold flex items-center gap-2 shadow-sm transition">
                  <svg class="w-4 h-4 text-amber-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z"/>
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 13a3 3 0 11-6 0 3 3 0 016 0z"/>
                  </svg>
                  <span>Prendre / Ajouter photo</span>
                  <input type="file" accept="image/*" capture="environment" multiple class="hidden"
                    onchange="handlePhotoUpload(${item.id}, event)">
                </label>
              </div>

              <!-- Aperçu miniature des photos prises -->
              ${state.photos.length > 0 ? `
                <div class="grid grid-cols-3 sm:grid-cols-4 gap-2 pt-1">
                  ${state.photos.map((photo, idx) => `
                    <div class="relative group rounded-lg overflow-hidden border border-slate-300 aspect-square bg-slate-100">
                      <img src="${photo.dataUrl}" alt="Preuve ${idx + 1}" class="w-full h-full object-cover">
                      <button type="button" onclick="removePhoto(${item.id}, ${idx})"
                        class="absolute top-1 right-1 w-6 h-6 bg-rose-600 text-white rounded-full text-xs font-bold flex items-center justify-center shadow">
                        ✕
                      </button>
                      <span class="absolute bottom-0 inset-x-0 bg-black/65 text-white text-[9px] px-1 py-0.5 text-center truncate">
                        ${photo.timestamp}
                      </span>
                    </div>
                  `).join('')}
                </div>
              ` : ''}
            </div>
          </div>
        `;

        container.appendChild(card);
      });

      updateProgressAndAlerts();
    }

    function setCheckStatus(id, status) {
      inspectionState[id].status = status;
      renderChecklist();
    }

    function toggleAnomalyTag(id, tag) {
      const tags = inspectionState[id].selectedTags;
      const idx = tags.indexOf(tag);
      if (idx > -1) {
        tags.splice(idx, 1);
      } else {
        tags.push(tag);
      }
      renderChecklist();
    }

    function updateObservation(id, value) {
      inspectionState[id].observation = value;
    }

    // Bouton pratique "Tout marquer OUI (OK)"
    function markAllOk() {
      CHECKLIST_ITEMS.forEach(item => {
        if (inspectionState[item.id].status === null) {
          inspectionState[item.id].status = 'OUI';
        }
      });
      renderChecklist();
      showToast("Tous les points non renseignés ont été marqués OUI (OK).", "success");
    }

    // Compression et horodatage automatique des photos prises sur smartphone
    function handlePhotoUpload(id, event) {
      const files = Array.from(event.target.files);
      if (!files.length) return;

      const nowStr = new Date().toLocaleTimeString('fr-FR', { hour: '2-digit', minute: '2-digit' });

      files.forEach(file => {
        const reader = new FileReader();
        reader.onload = function(e) {
          const img = new Image();
          img.onload = function() {
            // Redimensionnement max 1000px pour économiser la mémoire du téléphone et accélérer le PDF
            const maxDim = 1000;
            let w = img.width;
            let h = img.height;
            if (w > maxDim || h > maxDim) {
              if (w > h) {
                h = Math.round((h * maxDim) / w);
                w = maxDim;
              } else {
                w = Math.round((w * maxDim) / h);
                h = maxDim;
              }
            }
            const offCanvas = document.createElement('canvas');
            offCanvas.width = w;
            offCanvas.height = h;
            const ctx = offCanvas.getContext('2d');
            ctx.drawImage(img, 0, 0, w, h);

            // Incrustation discrète de l'horodatage en bas à droite de la photo
            const stamp = `${document.getElementById('input-remorque').value || 'SEMI'} - ${new Date().toLocaleDateString('fr-FR')} ${nowStr}`;
            ctx.fillStyle = "rgba(0, 0, 0, 0.65)";
            ctx.fillRect(0, h - 26, w, 26);
            ctx.fillStyle = "#ffffff";
            ctx.font = "bold 13px Inter, sans-serif";
            ctx.fillText(stamp, 8, h - 8);

            const compressedDataUrl = offCanvas.toDataURL('image/jpeg', 0.78);
            inspectionState[id].photos.push({
              dataUrl: compressedDataUrl,
              timestamp: nowStr
            });
            renderChecklist();
          };
          img.src = e.target.result;
        };
        reader.readAsDataURL(file);
      });
    }

    function removePhoto(id, photoIndex) {
      inspectionState[id].photos.splice(photoIndex, 1);
      renderChecklist();
    }

    // Mise à jour de la barre de progression et de l'alerte schéma (points 6, 7 ou 9)
    function updateProgressAndAlerts() {
      const checkedCount = CHECKLIST_ITEMS.filter(item => inspectionState[item.id].status !== null).length;
      const pct = Math.round((checkedCount / CHECKLIST_ITEMS.length) * 100);

      document.getElementById('progress-bar').style.width = `${pct}%`;
      document.getElementById('progress-text').textContent = `${checkedCount} / 11 vérifiés`;

      const needsSchema = [6, 7, 9].some(id => inspectionState[id].status === 'NON');
      const alertBox = document.getElementById('schema-alert');
      if (needsSchema) {
        alertBox.classList.remove('hidden');
      } else {
        alertBox.classList.add('hidden');
      }
    }

    /*************************************************************************
     * 4. SCHÉMA INTERACTIF DE LA SEMI-REMORQUE (CANVAS VECTORIEL + DESSIN)
     *************************************************************************/
    let schemaCanvas, schemaCtx;
    let schemaStrokes = []; // Liste des tracés [{ color, points: [{x, y}] }]
    let currentStroke = null;
    let schemaColor = '#dc2626';

    function initSchemaCanvas() {
      schemaCanvas = document.getElementById('trailer-canvas');
      schemaCtx = schemaCanvas.getContext('2d');

      resizeSchemaCanvas();
      window.addEventListener('resize', resizeSchemaCanvas);

      // Événements souris
      schemaCanvas.addEventListener('mousedown', startSchemaDraw);
      schemaCanvas.addEventListener('mousemove', moveSchemaDraw);
      window.addEventListener('mouseup', endSchemaDraw);

      // Événements tactiles
      schemaCanvas.addEventListener('touchstart', (e) => {
        e.preventDefault();
        startSchemaDraw(e.touches[0]);
      }, { passive: false });
      schemaCanvas.addEventListener('touchmove', (e) => {
        e.preventDefault();
        moveSchemaDraw(e.touches[0]);
      }, { passive: false });
      schemaCanvas.addEventListener('touchend', endSchemaDraw);
    }

    function resizeSchemaCanvas() {
      const containerWidth = schemaCanvas.parentElement.clientWidth;
      // Ratio largeur / hauteur adapté aux 2 vues superposées
      const logicalWidth = 800;
      const logicalHeight = 440;
      schemaCanvas.width = logicalWidth;
      schemaCanvas.height = logicalHeight;
      redrawSchema();
    }

    function getCanvasCoords(canvas, clientX, clientY) {
      const rect = canvas.getBoundingClientRect();
      return {
        x: ((clientX - rect.left) / rect.width) * canvas.width,
        y: ((clientY - rect.top) / rect.height) * canvas.height
      };
    }

    function startSchemaDraw(e) {
      const pos = getCanvasCoords(schemaCanvas, e.clientX, e.clientY);
      currentStroke = { color: schemaColor, points: [pos] };
      schemaStrokes.push(currentStroke);
      redrawSchema();
    }

    function moveSchemaDraw(e) {
      if (!currentStroke) return;
      const pos = getCanvasCoords(schemaCanvas, e.clientX, e.clientY);
      currentStroke.points.push(pos);
      redrawSchema();
    }

    function endSchemaDraw() {
      currentStroke = null;
    }

    function setSchemaColor(hex) {
      schemaColor = hex;
      document.getElementById('color-red').classList.toggle('ring-2', hex === '#dc2626');
      document.getElementById('color-red').classList.toggle('opacity-75', hex !== '#dc2626');
      document.getElementById('color-orange').classList.toggle('ring-2', hex === '#ea580c');
      document.getElementById('color-orange').classList.toggle('opacity-75', hex !== '#ea580c');
    }

    function undoSchemaStroke() {
      schemaStrokes.pop();
      redrawSchema();
    }

    function clearSchemaCanvas() {
      schemaStrokes = [];
      redrawSchema();
    }

    // Dessin vectoriel haute netteté des 2 profils de la semi-remorque 3 essieux
    function drawTrailerBlueprint(ctx, w, h) {
      ctx.fillStyle = '#ffffff';
      ctx.fillRect(0, 0, w, h);

      // Ligne de séparation centrale
      ctx.strokeStyle = '#e2e8f0';
      ctx.lineWidth = 1.5;
      ctx.setLineDash([6, 6]);
      ctx.beginPath();
      ctx.moveTo(20, h / 2);
      ctx.lineTo(w - 20, h / 2);
      ctx.stroke();
      ctx.setLineDash([]);

      ctx.strokeStyle = '#1e293b';
      ctx.fillStyle = '#334155';
      ctx.lineWidth = 2.2;
      ctx.lineCap = 'round';
      ctx.lineJoin = 'round';

      // =========================================================================
      // VUE 1 (HAUT) : CÔTÉ DROIT (ARRIÈRE À GAUCHE -> AVANT À DROITE) + FACE AVANT
      // =========================================================================
      ctx.font = 'bold 12px Inter, sans-serif';
      ctx.fillStyle = '#475569';
      ctx.fillText('VUE CÔTÉ DROIT', 30, 24);
      ctx.fillText('FACE AVANT (TABLIER)', 615, 24);

      // Caisse latérale droite
      ctx.strokeStyle = '#0f172a';
      ctx.fillStyle = '#f8fafc';
      ctx.fillRect(40, 36, 510, 120);
      ctx.strokeRect(40, 36, 510, 120);

      // Montants verticaux / ridelles de la caisse
      ctx.strokeStyle = '#cbd5e1';
      ctx.lineWidth = 1.2;
      for (let x = 125; x < 550; x += 85) {
        ctx.beginPath();
        ctx.moveTo(x, 36);
        ctx.lineTo(x, 156);
        ctx.stroke();
      }

      // Châssis inférieur droit
      ctx.strokeStyle = '#0f172a';
      ctx.lineWidth = 2.2;
      ctx.beginPath();
      ctx.moveTo(40, 162);
      ctx.lineTo(550, 162);
      ctx.stroke();

      // Coffre à extincteur / palette sous châssis
      ctx.strokeRect(270, 162, 95, 22);
      ctx.font = '9px Inter, sans-serif';
      ctx.fillStyle = '#64748b';
      ctx.fillText('COFFRE', 298, 176);

      // 3 Essieux / Roues (à gauche)
      [105, 155, 205].forEach(cx => {
        drawWheel(ctx, cx, 180, 21);
      });

      // Béquilles (à droite)
      ctx.strokeStyle = '#0f172a';
      ctx.lineWidth = 2.5;
      ctx.strokeRect(445, 162, 16, 36);
      ctx.beginPath();
      ctx.moveTo(438, 198);
      ctx.lineTo(468, 198);
      ctx.stroke();
      // Manivelle
      ctx.beginPath();
      ctx.moveTo(461, 175);
      ctx.lineTo(474, 175);
      ctx.lineTo(474, 186);
      ctx.stroke();

      // Face avant (Tablier) à droite
      ctx.lineWidth = 2.2;
      ctx.fillStyle = '#f8fafc';
      ctx.fillRect(600, 36, 160, 120);
      ctx.strokeRect(600, 36, 160, 120);
      // Prises d'air / frein / hayon sur tablier avant
      ctx.strokeRect(655, 115, 50, 24);
      ctx.fillStyle = '#475569';
      ctx.font = 'bold 9px Inter, sans-serif';
      ctx.fillText('PRISES / FREIN', 647, 150);

      // =========================================================================
      // VUE 2 (BAS) : CÔTÉ GAUCHE (AVANT À GAUCHE -> ARRIÈRE À DROITE) + PORTES AR
      // =========================================================================
      ctx.font = 'bold 12px Inter, sans-serif';
      ctx.fillStyle = '#475569';
      ctx.fillText('VUE CÔTÉ GAUCHE', 30, 242);
      ctx.fillText('CADRE & PORTES ARRIÈRE + HAYON', 585, 242);

      // Caisse latérale gauche
      ctx.strokeStyle = '#0f172a';
      ctx.fillStyle = '#f8fafc';
      ctx.fillRect(40, 254, 510, 120);
      ctx.strokeRect(40, 254, 510, 120);

      // Montants verticaux
      ctx.strokeStyle = '#cbd5e1';
      ctx.lineWidth = 1.2;
      for (let x = 125; x < 550; x += 85) {
        ctx.beginPath();
        ctx.moveTo(x, 254);
        ctx.lineTo(x, 374);
        ctx.stroke();
      }

      // Châssis inférieur gauche
      ctx.strokeStyle = '#0f172a';
      ctx.lineWidth = 2.2;
      ctx.beginPath();
      ctx.moveTo(40, 380);
      ctx.lineTo(550, 380);
      ctx.stroke();

      // Béquille côté gauche
      ctx.strokeRect(130, 380, 16, 36);
      ctx.beginPath();
      ctx.moveTo(123, 416);
      ctx.lineTo(153, 416);
      ctx.stroke();

      // 3 Essieux / Roues (vers l'arrière droit de la vue gauche)
      [385, 435, 485].forEach(cx => {
        drawWheel(ctx, cx, 398, 21);
      });

      // Cadre arrière & Portes battantes (à droite)
      ctx.fillStyle = '#f8fafc';
      ctx.fillRect(600, 254, 160, 120);
      ctx.strokeRect(600, 254, 160, 120);

      // Séparation centrale des 2 portes arrière
      ctx.beginPath();
      ctx.moveTo(680, 254);
      ctx.lineTo(680, 374);
      ctx.stroke();

      // Crémones / Fermoirs des portes
      ctx.lineWidth = 1.6;
      [635, 665, 695, 725].forEach(fx => {
        ctx.beginPath();
        ctx.moveTo(fx, 254);
        ctx.lineTo(fx, 374);
        ctx.stroke();
      });

      // Charnières latérales
      [272, 314, 356].forEach(hy => {
        ctx.fillStyle = '#0f172a';
        ctx.fillRect(596, hy - 3, 10, 6);
        ctx.fillRect(754, hy - 3, 10, 6);
      });

      // Barre anti-encastrement, feux et tampons arrière
      ctx.lineWidth = 2.2;
      ctx.strokeRect(600, 380, 160, 14);
      // Feux arrière gauche et droit
      ctx.fillStyle = '#ef4444';
      ctx.fillRect(605, 383, 22, 8);
      ctx.fillRect(733, 383, 22, 8);
      // Plaque immatriculation arrière
      ctx.fillStyle = '#ffffff';
      ctx.strokeRect(658, 382, 44, 10);
    }

    function drawWheel(ctx, cx, cy, r) {
      ctx.strokeStyle = '#0f172a';
      ctx.fillStyle = '#334155';
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.arc(cx, cy, r, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();

      ctx.fillStyle = '#e2e8f0';
      ctx.beginPath();
      ctx.arc(cx, cy, r * 0.48, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();
    }

    function redrawSchema() {
      drawTrailerBlueprint(schemaCtx, schemaCanvas.width, schemaCanvas.height);

      // Redessiner les tracés utilisateur
      schemaStrokes.forEach(stroke => {
        if (!stroke.points.length) return;
        schemaCtx.strokeStyle = stroke.color;
        schemaCtx.lineWidth = 4.5;
        schemaCtx.lineCap = 'round';
        schemaCtx.lineJoin = 'round';
        schemaCtx.beginPath();
        schemaCtx.moveTo(stroke.points[0].x, stroke.points[0].y);
        for (let i = 1; i < stroke.points.length; i++) {
          schemaCtx.lineTo(stroke.points[i].x, stroke.points[i].y);
        }
        schemaCtx.stroke();
      });
    }

    /*************************************************************************
     * 5. PAVÉ DE SIGNATURE TACTILE FLUIDE (CANVAS HTML5)
     *************************************************************************/
    let sigCanvas, sigCtx;
    let isSigning = false;
    let hasSigned = false;

    function initSignatureCanvas() {
      sigCanvas = document.getElementById('signature-canvas');
      sigCtx = sigCanvas.getContext('2d');
      resizeSignatureCanvas();

      sigCanvas.addEventListener('mousedown', startSign);
      sigCanvas.addEventListener('mousemove', moveSign);
      window.addEventListener('mouseup', endSign);

      sigCanvas.addEventListener('touchstart', (e) => {
        e.preventDefault();
        startSign(e.touches[0]);
      }, { passive: false });
      sigCanvas.addEventListener('touchmove', (e) => {
        e.preventDefault();
        moveSign(e.touches[0]);
      }, { passive: false });
      sigCanvas.addEventListener('touchend', endSign);
    }

    function resizeSignatureCanvas() {
      sigCanvas.width = 600;
      sigCanvas.height = 200;
      sigCtx.strokeStyle = '#0f172a';
      sigCtx.lineWidth = 3.5;
      sigCtx.lineCap = 'round';
      sigCtx.lineJoin = 'round';
    }

    function startSign(e) {
      isSigning = true;
      hasSigned = true;
      document.getElementById('signature-placeholder').classList.add('hidden');
      const pos = getCanvasCoords(sigCanvas, e.clientX, e.clientY);
      sigCtx.beginPath();
      sigCtx.moveTo(pos.x, pos.y);
    }

    function moveSign(e) {
      if (!isSigning) return;
      const pos = getCanvasCoords(sigCanvas, e.clientX, e.clientY);
      sigCtx.lineTo(pos.x, pos.y);
      sigCtx.stroke();
    }

    function endSign() {
      isSigning = false;
    }

    function clearSignature() {
      sigCtx.clearRect(0, 0, sigCanvas.width, sigCanvas.height);
      hasSigned = false;
      document.getElementById('signature-placeholder').classList.remove('hidden');
    }

    /*************************************************************************
     * 6. VALIDATION COMPLÈTE, GÉNÉRATION DU RAPPORT & SAUVEGARDE LOCALE
     *************************************************************************/
    function validateAndGenerateReport() {
      const entrepot = document.getElementById('input-entrepot').value;
      const datetime = document.getElementById('input-datetime').value;
      const voyage = document.getElementById('input-voyage').value.trim();
      const transpSelect = document.getElementById('select-transporteur').value;
      const transpAutre = document.getElementById('input-transporteur-autre').value.trim();
      const transporteur = transpSelect === 'AUTRE' ? transpAutre : transpSelect;
      const remorque = document.getElementById('input-remorque').value.trim().toUpperCase();
      const nom = document.getElementById('input-nom').value.trim().toUpperCase();
      const prenom = document.getElementById('input-prenom').value.trim();

      // 1. Vérification des champs d'en-tête
      if (!datetime || !voyage || !transporteur || !remorque || !nom || !prenom) {
        showToast("Veuillez remplir tous les champs obligatoires de la section 1 (Voyage, Transporteur, Remorque, Nom et Prénom).", "error");
        window.scrollTo({ top: 0, behavior: 'smooth' });
        return;
      }

      // 2. Vérification des 11 points de contrôle
      for (const item of CHECKLIST_ITEMS) {
        const st = inspectionState[item.id];
        if (!st.status) {
          showToast(`Le point n°${item.id} (${item.label}) n'a pas encore été vérifié.`, "error");
          document.getElementById(`check-card-${item.id}`).scrollIntoView({ behavior: 'smooth', block: 'center' });
          return;
        }
        // Photo obligatoire dès que NON est sélectionné
        if (st.status === 'NON' && st.photos.length === 0) {
          showToast(`Photo obligatoire manquante pour le point n°${item.id} (${item.label}).`, "error");
          document.getElementById(`check-card-${item.id}`).scrollIntoView({ behavior: 'smooth', block: 'center' });
          return;
        }
      }

      // 3. Vérification de l'attestation et de la signature
      if (!document.getElementById('checkbox-certify').checked) {
        showToast("Veuillez cocher la case de certification avant de valider.", "error");
        return;
      }
      if (!hasSigned) {
        showToast("La signature tactile du chauffeur est obligatoire.", "error");
        return;
      }

      // Construction de l'objet rapport complet
      const dateObj = new Date(datetime);
      const yyyy = dateObj.getFullYear();
      const mm = String(dateObj.getMonth() + 1).padStart(2, '0');
      const dd = String(dateObj.getDate()).padStart(2, '0');
      const cleanEntrepot = entrepot.replace(/\s+/g, '');
      const cleanRemorque = remorque.replace(/[^A-Z0-9]/g, '');
      const fileName = `${yyyy}-${mm}-${dd}_${cleanEntrepot}_${cleanRemorque}_${voyage}`;

      const reportData = {
        id: Date.now(),
        fileName,
        entrepot,
        datetimeFormatted: dateObj.toLocaleString('fr-FR', { dateStyle: 'short', timeStyle: 'short' }),
        voyage,
        transporteur,
        remorque,
        chauffeur: `${nom} ${prenom}`,
        items: CHECKLIST_ITEMS.map(item => ({
          id: item.id,
          label: item.label,
          status: inspectionState[item.id].status,
          tags: [...inspectionState[item.id].selectedTags],
          observation: inspectionState[item.id].observation,
          photos: [...inspectionState[item.id].photos]
        })),
        schemaDataUrl: schemaCanvas.toDataURL('image/png'),
        signatureDataUrl: sigCanvas.toDataURL('image/png')
      };

      lastGeneratedReport = reportData;
      saveReportToHistory(reportData);
      displayReportModal(reportData);
    }

    function displayReportModal(report) {
      document.title = report.fileName; // Définit le nom suggéré lors de l'enregistrement PDF
      document.getElementById('report-filename-display').textContent = `${report.fileName}.pdf`;

      document.getElementById('rep-entrepot').textContent = report.entrepot;
      document.getElementById('rep-date').textContent = `LE : ${report.datetimeFormatted}`;
      document.getElementById('rep-voyage').textContent = report.voyage;
      document.getElementById('rep-transporteur').textContent = report.transporteur;
      document.getElementById('rep-remorque').textContent = report.remorque;
      document.getElementById('rep-chauffeur').textContent = report.chauffeur;

      // Remplir le tableau des 11 points
      const tbody = document.getElementById('rep-checklist-body');
      tbody.innerHTML = '';
      const allPhotos = [];

      report.items.forEach(item => {
        const isNon = item.status === 'NON';
        const details = [];
        if (item.tags.length > 0) details.push(item.tags.join(', '));
        if (item.observation) details.push(item.observation);

        item.photos.forEach(p => {
          allPhotos.push({
            label: `${item.id}. ${item.label}`,
            dataUrl: p.dataUrl,
            timestamp: p.timestamp
          });
        });

        const tr = document.createElement('tr');
        tr.className = isNon ? 'bg-rose-50' : '';
        tr.innerHTML = `
          <td class="border border-slate-300 px-2.5 py-1.5 font-semibold">${item.id}. ${item.label}</td>
          <td class="border border-slate-300 px-2 py-1.5 text-center font-black ${isNon ? 'text-rose-700' : 'text-emerald-700'}">
            ${item.status}
          </td>
          <td class="border border-slate-300 px-2.5 py-1.5 ${isNon ? 'font-bold text-rose-900' : 'text-slate-500'}">
            ${details.length > 0 ? escapeHtml(details.join(' — ')) : (isNon ? 'Défaut signalé' : 'RAS')}
          </td>
        `;
        tbody.appendChild(tr);
      });

      // Schéma et signature
      document.getElementById('rep-schema-img').src = report.schemaDataUrl;
      document.getElementById('rep-signature-img').src = report.signatureDataUrl;
      document.getElementById('rep-sign-date').textContent = report.datetimeFormatted;

      // Photos justificatives
      const photosSection = document.getElementById('rep-photos-section');
      const photosGrid = document.getElementById('rep-photos-grid');
      photosGrid.innerHTML = '';

      if (allPhotos.length > 0) {
        photosSection.classList.remove('hidden');
        allPhotos.forEach(photo => {
          const div = document.createElement('div');
          div.className = 'border border-slate-300 rounded-lg overflow-hidden bg-slate-50';
          div.innerHTML = `
            <img src="${photo.dataUrl}" alt="${photo.label}" class="w-full h-36 object-cover">
            <div class="p-1.5 text-[10px] font-bold text-slate-800 bg-white border-t border-slate-200 flex justify-between">
              <span class="truncate">${photo.label}</span>
              <span class="text-slate-500 shrink-0 ml-1">${photo.timestamp}</span>
            </div>
          `;
          photosGrid.appendChild(div);
        });
      } else {
        photosSection.classList.add('hidden');
      }

      document.getElementById('report-modal').classList.remove('hidden');
    }

    function closeReportModal() {
      document.getElementById('report-modal').classList.add('hidden');
      document.title = "Rapport de Contrôle Semi-Remorque — Vendin / Vendin 2";
    }

    function printOrSavePDF() {
      window.print();
    }

    // Génération d'un e-mail pré-rempli prêt à envoyer à l'exploitation
    function sendReportByEmail() {
      if (!lastGeneratedReport) return;
      const r = lastGeneratedReport;
      const anomalies = r.items.filter(i => i.status === 'NON');

      let body = `RAPPORT DE CONTRÔLE SEMI-REMORQUE\n`;
      body += `====================================\n`;
      body += `Entrepôt : ${r.entrepot}\n`;
      body += `Date / Heure : ${r.datetimeFormatted}\n`;
      body += `Voyage N° : ${r.voyage}\n`;
      body += `Transporteur : ${r.transporteur}\n`;
      body += `Remorque N° : ${r.remorque}\n`;
      body += `Chauffeur : ${r.chauffeur}\n\n`;

      if (anomalies.length === 0) {
        body += `ÉTAT GÉNÉRAL : AUCUN DÉFAUT SIGNALÉ (11/11 OK)\n`;
      } else {
        body += `ANOMALIES RELEVÉES (${anomalies.length}) :\n`;
        anomalies.forEach(a => {
          const details = [...a.tags, a.observation].filter(Boolean).join(', ');
          body += `- [NON] ${a.label} : ${details || 'Voir photos'} (${a.photos.length} photo(s))\n`;
        });
      }
      body += `\nNote : Pensez à joindre le PDF (${r.fileName}.pdf) enregistré depuis l'application.`;

      const subject = encodeURIComponent(`Contrôle Départ ${r.entrepot} - Remorque ${r.remorque} - Voyage ${r.voyage}`);
      window.location.href = `mailto:?subject=${subject}&body=${encodeURIComponent(body)}`;
    }

    // Réinitialiser le formulaire pour un nouveau contrôle
    function resetForNewInspection() {
      closeReportModal();
      document.getElementById('input-voyage').value = '';
      document.getElementById('select-transporteur').value = '';
      toggleOtherTransporteur();
      document.getElementById('input-remorque').value = '';
      document.getElementById('input-nom').value = '';
      document.getElementById('input-prenom').value = '';
      document.getElementById('checkbox-certify').checked = false;

      initDateTime();
      CHECKLIST_ITEMS.forEach(item => {
        inspectionState[item.id] = {
          status: null,
          selectedTags: [],
          observation: "",
          photos: []
        };
      });
      renderChecklist();
      clearSchemaCanvas();
      clearSignature();
      window.scrollTo({ top: 0, behavior: 'smooth' });
      showToast("Formulaire prêt pour un nouveau contrôle.", "success");
    }

    /*************************************************************************
     * 7. HISTORIQUE LOCAL (LOCALSTORAGE)
     *************************************************************************/
    const STORAGE_KEY = 'vendin_semi_inspections_v1';

    function getSavedReports() {
      try {
        return JSON.parse(localStorage.getItem(STORAGE_KEY)) || [];
      } catch (e) {
        return [];
      }
    }

    function saveReportToHistory(report) {
      const list = getSavedReports();
      // On conserve les 15 derniers rapports (sans dupliquer les lourdes photos dans localStorage pour éviter le quota)
      const lightweightReport = {
        ...report,
        items: report.items.map(i => ({ ...i, photos: [] }))
      };
      list.unshift(lightweightReport);
      if (list.length > 15) list.length = 15;
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(list));
      } catch (e) {
        console.warn("Mémoire locale saturée");
      }
      updateHistoryBadge();
    }

    function updateHistoryBadge() {
      document.getElementById('history-count').textContent = getSavedReports().length;
    }

    function openHistoryModal() {
      const list = getSavedReports();
      const container = document.getElementById('history-list');
      container.innerHTML = '';

      if (list.length === 0) {
        container.innerHTML = `<p class="text-center text-sm text-slate-500 py-8">Aucun contrôle enregistré sur cet appareil.</p>`;
      } else {
        list.forEach(rep => {
          const anomaliesCount = rep.items.filter(i => i.status === 'NON').length;
          const div = document.createElement('div');
          div.className = 'p-3.5 rounded-xl border border-slate-200 bg-slate-50 flex items-center justify-between gap-3';
          div.innerHTML = `
            <div>
              <div class="flex items-center gap-2">
                <span class="px-2 py-0.5 bg-slate-900 text-white text-[10px] font-bold rounded">${rep.entrepot}</span>
                <span class="font-extrabold text-sm text-slate-900">${rep.remorque}</span>
                <span class="text-xs text-slate-500">Voyage #${rep.voyage}</span>
              </div>
              <p class="text-xs text-slate-600 mt-1">${rep.datetimeFormatted} — ${rep.chauffeur} (${rep.transporteur})</p>
              <span class="inline-block mt-1 text-[11px] font-bold ${anomaliesCount > 0 ? 'text-rose-600' : 'text-emerald-600'}">
                ${anomaliesCount > 0 ? `${anomaliesCount} anomalie(s) signalée(s)` : 'Aucun défaut (OK)'}
              </span>
            </div>
            <button type="button" onclick="reopenHistoricalReport(${rep.id})"
              class="px-3 py-2 bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold rounded-lg shrink-0">
              Ouvrir
            </button>
          `;
          container.appendChild(div);
        });
      }

      document.getElementById('history-modal').classList.remove('hidden');
    }

    function closeHistoryModal() {
      document.getElementById('history-modal').classList.add('hidden');
    }

    function reopenHistoricalReport(id) {
      const rep = getSavedReports().find(r => r.id === id);
      if (!rep) return;
      closeHistoryModal();
      lastGeneratedReport = rep;
      displayReportModal(rep);
    }

    /*************************************************************************
     * 8. UTILITAIRES UI (NOTIFICATIONS & ÉCHAPPEMENT HTML)
     *************************************************************************/
    let toastTimer = null;
    function showToast(msg, type = "error") {
      const box = document.getElementById('toast-box');
      const icon = document.getElementById('toast-icon');
      document.getElementById('toast-message').textContent = msg;

      if (type === "success") {
        icon.className = "mt-0.5 text-emerald-400";
        icon.innerHTML = `<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M5 13l4 4L19 7"/></svg>`;
      } else {
        icon.className = "mt-0.5 text-rose-400";
        icon.innerHTML = `<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"/></svg>`;
      }

      box.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(hideToast, 4500);
    }

    function hideToast() {
      document.getElementById('toast-box').classList.add('hidden');
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }
  </script>
</body>
</html>
