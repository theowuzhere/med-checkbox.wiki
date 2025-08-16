<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>Medication Checklist</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        /* Basic styles for a full-screen app-like experience on iOS */
        html, body {
            height: 100%;
            margin: 0;
            padding: 0;
            overflow: hidden;
            font-family: 'Inter', sans-serif;
        }
        #app {
            display: flex;
            flex-direction: column;
            height: 100vh; /* Full viewport height */
            height: -webkit-fill-available; /* For iOS Safari */
        }
        /* Custom scrollbar for a cleaner look */
        .custom-scrollbar::-webkit-scrollbar {
            width: 6px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
            background: #f1f1f1;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: #888;
            border-radius: 3px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb:hover {
            background: #555;
        }
        /* Hide file input */
        .hidden-file-input {
            display: none;
        }
        /* Custom checkbox style */
        .dose-checkbox {
            appearance: none;
            -webkit-appearance: none;
            height: 2.25rem; /* 36px */
            width: 2.25rem; /* 36px */
            background-color: #f3f4f6; /* gray-100 */
            border-radius: 0.5rem; /* 8px */
            border: 2px solid #d1d5db; /* gray-300 */
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.2s ease-in-out;
        }
        .dose-checkbox:checked {
            background-color: #3b82f6; /* blue-500 */
            border-color: #2563eb; /* blue-600 */
        }
        .dose-checkbox:checked::before {
            content: '✔';
            color: white;
            font-size: 1.5rem; /* 24px */
            font-weight: bold;
        }
    </style>
</head>
<body class="bg-gray-100 antialiased">

    <div id="app" class="max-w-md mx-auto bg-white shadow-lg">

        <!-- Header -->
        <header class="bg-blue-600 text-white p-4 flex justify-between items-center shadow-md flex-shrink-0">
            <h1 class="text-xl font-bold">Today's Medications</h1>
        </header>

        <!-- Medication List -->
        <main id="medicationList" class="flex-grow p-4 overflow-y-auto custom-scrollbar space-y-4">
            <!-- Medication items will be injected here by JavaScript -->
            <div id="emptyState" class="text-center py-10">
                <svg xmlns="http://www.w3.org/2000/svg" class="mx-auto h-12 w-12 text-gray-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
                </svg>
                <h3 class="mt-2 text-sm font-medium text-gray-900">No Medications Today</h3>
                <p class="mt-1 text-sm text-gray-500">Add a medication or check back tomorrow.</p>
            </div>
        </main>

        <!-- Add Medication Button -->
        <footer class="p-4 flex-shrink-0 border-t border-gray-200">
            <button id="addMedButton" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-4 rounded-lg shadow-lg transition-transform transform hover:scale-105">
                Add New Medication
            </button>
        </footer>

        <!-- Modal for adding a new medication -->
        <div id="addMedModal" class="fixed inset-0 bg-gray-800 bg-opacity-75 flex items-center justify-center p-4 hidden">
            <div class="bg-white rounded-lg shadow-xl w-full max-w-sm p-6 space-y-4">
                <h2 class="text-lg font-bold text-gray-800">Add Medication</h2>
                <form id="addMedForm">
                    <!-- Medication Name -->
                    <input type="text" id="medName" placeholder="Medication Name (e.g., Vitamin D)" class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent" required>
                    
                    <!-- Time to Take -->
                    <input type="time" id="medTime" class="w-full p-3 mt-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent" required>

                    <!-- Frequency Dropdown -->
                    <select id="medFreq" class="w-full p-3 mt-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent bg-white" required>
                        <option value="" disabled selected>Select Frequency</option>
                        <option value="5 times a day">5 times a day</option>
                        <option value="4 times a day">4 times a day</option>
                        <option value="3 times a day">3 times a day</option>
                        <option value="2 times a day">2 times a day</option>
                        <option value="1 time a day">1 time a day</option>
                        <option value="Every other day">Every other day</option>
                        <option value="Every 3 days">Every 3 days</option>
                        <option value="Every 4 days">Every 4 days</option>
                        <option value="Every 5 days">Every 5 days</option>
                        <option value="Every 6 days">Every 6 days</option>
                        <option value="Every 7 days">Every 7 days</option>
                        <option value="Every 2 weeks">Every 2 weeks</option>
                        <option value="Every 3 weeks">Every 3 weeks</option>
                        <option value="Every month">Every month</option>
                    </select>

                    <!-- Photo Upload -->
                    <input type="file" id="medPhoto" accept="image/*" class="hidden-file-input">
                    <button type="button" id="uploadButton" class="w-full text-blue-600 border border-blue-600 bg-blue-50 hover:bg-blue-100 font-semibold py-3 px-4 mt-3 rounded-lg transition">
                        Upload Bottle Photo
                    </button>
                    <img id="photoPreview" src="" alt="Photo Preview" class="mt-3 rounded-lg hidden max-h-32 mx-auto"/>

                    <!-- Action Buttons -->
                    <div class="flex justify-end space-x-3 mt-6">
                        <button type="button" id="cancelButton" class="px-4 py-2 bg-gray-200 text-gray-800 rounded-lg hover:bg-gray-300">Cancel</button>
                        <button type="submit" class="px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700">Save</button>
                    </div>
                </form>
            </div>
        </div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // DOM Elements
            const addMedButton = document.getElementById('addMedButton');
            const addMedModal = document.getElementById('addMedModal');
            const cancelButton = document.getElementById('cancelButton');
            const addMedForm = document.getElementById('addMedForm');
            const medicationList = document.getElementById('medicationList');
            const emptyState = document.getElementById('emptyState');
            const uploadButton = document.getElementById('uploadButton');
            const medPhotoInput = document.getElementById('medPhoto');
            const photoPreview = document.getElementById('photoPreview');

            // App state
            let medications = JSON.parse(localStorage.getItem('medications')) || [];
            let photoDataUrl = null;

            // --- Event Listeners ---

            addMedButton.addEventListener('click', () => addMedModal.classList.remove('hidden'));
            cancelButton.addEventListener('click', () => closeModal());
            addMedModal.addEventListener('click', (e) => { if (e.target === addMedModal) closeModal(); });
            uploadButton.addEventListener('click', () => medPhotoInput.click());

            medPhotoInput.addEventListener('change', (event) => {
                const file = event.target.files[0];
                if (file) {
                    const reader = new FileReader();
                    reader.onload = (e) => {
                        photoDataUrl = e.target.result;
                        photoPreview.src = photoDataUrl;
                        photoPreview.classList.remove('hidden');
                        uploadButton.textContent = 'Change Photo';
                    };
                    reader.readAsDataURL(file);
                }
            });

            addMedForm.addEventListener('submit', (e) => {
                e.preventDefault();
                const name = document.getElementById('medName').value;
                const time = document.getElementById('medTime').value;
                const freq = document.getElementById('medFreq').value;

                let numDoses = 1;
                if (freq.includes('times a day')) {
                    numDoses = parseInt(freq.split(' ')[0], 10);
                }

                const newMed = {
                    id: Date.now(),
                    name,
                    time,
                    freq,
                    photo: photoDataUrl,
                    doses: Array(numDoses).fill(false),
                    startDate: Date.now() // Store the date it was added
                };

                medications.push(newMed);
                saveAndRender();
                closeModal();
            });

            medicationList.addEventListener('click', (e) => {
                const target = e.target;
                const card = target.closest('.med-card');
                if (!card) return;
                const medId = parseInt(card.dataset.id, 10);

                // Handle delete button click
                if (target.closest('.delete-btn')) {
                    medications = medications.filter(med => med.id !== medId);
                    saveAndRender();
                } 
                // Handle checkbox click
                else if (target.classList.contains('dose-checkbox')) {
                    const doseIndex = parseInt(target.dataset.doseIndex, 10);
                    const med = medications.find(m => m.id === medId);
                    if (med) {
                        med.doses[doseIndex] = target.checked;
                        // No re-render needed, just save the state
                        localStorage.setItem('medications', JSON.stringify(medications));
                    }
                }
            });

            // --- Functions ---
            
            function checkAndResetDailyStatus() {
                const today = new Date().toLocaleDateString();
                const lastResetDate = localStorage.getItem('lastResetDate');

                if (lastResetDate !== today) {
                    console.log('New day detected. Resetting medication statuses.');
                    medications.forEach(med => {
                        med.doses = med.doses.fill(false);
                    });
                    localStorage.setItem('medications', JSON.stringify(medications)); 
                    localStorage.setItem('lastResetDate', today);
                }
            }
            
            function isMedicationDueToday(med) {
                if (med.freq.includes('times a day')) {
                    return true; // Always show daily meds
                }

                const today = new Date();
                const startDate = new Date(med.startDate);
                today.setHours(0, 0, 0, 0);
                startDate.setHours(0, 0, 0, 0);

                const diffTime = Math.abs(today - startDate);
                const diffDays = Math.floor(diffTime / (1000 * 60 * 60 * 24));

                let interval = 0;
                switch (med.freq) {
                    case 'Every other day': interval = 2; break;
                    case 'Every 3 days': interval = 3; break;
                    case 'Every 4 days': interval = 4; break;
                    case 'Every 5 days': interval = 5; break;
                    case 'Every 6 days': interval = 6; break;
                    case 'Every 7 days': interval = 7; break;
                    case 'Every 2 weeks': interval = 14; break;
                    case 'Every 3 weeks': interval = 21; break;
                    case 'Every month': interval = 30; break; // Approximating month
                }

                return interval > 0 ? diffDays % interval === 0 : false;
            }

            function closeModal() {
                addMedForm.reset();
                photoPreview.classList.add('hidden');
                photoPreview.src = '';
                photoDataUrl = null;
                uploadButton.textContent = 'Upload Bottle Photo';
                addMedModal.classList.add('hidden');
            }

            function saveAndRender() {
                localStorage.setItem('medications', JSON.stringify(medications));
                renderMedications();
            }

            function renderMedications() {
                medicationList.innerHTML = '';
                const dueTodayMeds = medications.filter(isMedicationDueToday);

                if (dueTodayMeds.length === 0) {
                    medicationList.appendChild(emptyState);
                    emptyState.classList.remove('hidden');
                    return;
                }
                
                emptyState.classList.add('hidden');

                dueTodayMeds.sort((a, b) => a.time.localeCompare(b.time));

                dueTodayMeds.forEach(med => {
                    const card = document.createElement('div');
                    card.dataset.id = med.id;
                    card.className = 'med-card bg-white p-4 rounded-lg shadow-md flex items-start space-x-4';

                    const timeString = med.time;
                    let [hours, minutes] = timeString.split(':');
                    const ampm = hours >= 12 ? 'PM' : 'AM';
                    hours = hours % 12;
                    hours = hours ? hours : 12;
                    const formattedTime = `${hours}:${minutes} ${ampm}`;

                    const checkboxesHTML = med.doses.map((isChecked, index) => 
                        `<input type="checkbox" class="dose-checkbox" data-dose-index="${index}" ${isChecked ? 'checked' : ''}>`
                    ).join('');

                    card.innerHTML = `
                        ${med.photo ? `<img src="${med.photo}" alt="${med.name}" class="w-20 h-20 object-cover rounded-lg flex-shrink-0">` : `<div class="w-20 h-20 bg-gray-200 rounded-lg flex items-center justify-center text-gray-400 flex-shrink-0"><svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z" /><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 13a3 3 0 11-6 0 3 3 0 016 0z" /></svg></div>`}
                        <div class="flex-grow">
                            <h3 class="font-bold text-lg text-gray-800">${med.name}</h3>
                            <p class="text-gray-600">${med.freq}</p>
                            <p class="text-blue-600 font-semibold text-lg">${formattedTime}</p>
                            <div class="flex flex-wrap gap-2 mt-3">
                                ${checkboxesHTML}
                            </div>
                        </div>
                        <button class="delete-btn p-2 rounded-full hover:bg-red-100 transition flex-shrink-0">
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-red-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                            </svg>
                        </button>
                    `;
                    medicationList.appendChild(card);
                });
            }

            // --- Initial Load ---
            checkAndResetDailyStatus();
            renderMedications();
        });
    </script>
</body>
</html>

