<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Easy Online Screen Recorder Pro</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f9fafb;
            background-image: repeating-linear-gradient(
                45deg,
                rgba(0, 0, 0, 0.02) 0,
                rgba(0, 0, 0, 0.02) 1px,
                transparent 1px,
                transparent 10px
            );
            background-size: 10px 10px;
            background-attachment: fixed;
        }
        .main-container {
            min-height: 80vh;
        }
        .control-button {
            transition: all 0.3s ease;
        }
        .control-button:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }
        @keyframes pulse-red {
            0%, 100% {
                opacity: 1;
            }
            50% {
                opacity: 0.5;
            }
        }
        .animate-pulse-red {
            animation: pulse-red 1.5s infinite;
        }
    </style>
</head>
<body class="flex items-center justify-center p-6">
    <div class="w-full max-w-4xl bg-white rounded-2xl shadow-2xl border border-gray-200 overflow-hidden main-container flex flex-col">
        <!-- Header -->
        <header class="bg-gray-50 border-b border-gray-200 px-6 py-4 flex items-center justify-between">
            <div class="flex items-center gap-3">
                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-blue-600">
                    <path d="M12 22h3a2 2 0 0 0 2-2v-4a2 2 0 0 0-2-2v0a2 2 0 0 1-2-2v-2a2 2 0 0 1 2-2v0a2 2 0 0 0 2-2V4a2 2 0 0 0-2-2h-3a2 2 0 0 0-2 2v4a2 2 0 0 0 2 2v0a2 2 0 0 1 2 2v2a2 2 0 0 1-2 2v0a2 2 0 0 0-2 2v4a2 2 0 0 0 2 2z"/>
                </svg>
                <span class="font-bold text-xl text-gray-800">Easy Online Screen Recorder Pro</span>
            </div>
            <div class="flex items-center gap-2 text-sm text-gray-500">
                <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M5 12s2.5-3.5 5-3.5 5 3.5 5 3.5 2.5 3.5 5-3.5"></path>
                    <line x1="2" y1="2" x2="22" y2="22"></line>
                    <path d="M15 15a3 3 0 1 0 0-6 3 3 0 0 0 0 6z"></path>
                    <path d="M9 9a3 3 0 1 0 0-6 3 3 0 0 0 0 6z"></path>
                </svg>
                <span>Online</span>
            </div>
        </header>

        <!-- Main Content Area -->
        <main class="flex-1 p-8 flex flex-col items-center overflow-y-auto">
            <!-- Status Message -->
            <div id="message-container" class="w-full max-w-2xl mb-6 hidden">
                <div id="message-box" class="p-4 rounded-lg flex items-center justify-between">
                    <span id="message-text"></span>
                    <button onclick="document.getElementById('message-container').classList.add('hidden')" class="text-gray-500 hover:text-gray-700">&times;</button>
                </div>
            </div>

            <!-- Status & Controls -->
            <div class="w-full max-w-2xl mb-8">
                <!-- Status Bar -->
                <div class="bg-white rounded-xl shadow-md border border-gray-200 p-4 mb-6">
                    <div class="flex items-center justify-between">
                        <div class="flex items-center gap-6">
                            <div class="flex items-center gap-3">
                                <div id="status-dot" class="w-3 h-3 rounded-full bg-gray-400"></div>
                                <span id="status-text" class="font-mono text-lg text-gray-800">READY 00:00</span>
                            </div>
                            <div id="recording-stats" class="flex items-center gap-4 text-sm text-gray-600 hidden">
                                <div class="flex items-center gap-2">
                                    <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                                        <path d="M21 15V6a2 2 0 0 0-2-2H5a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h4"></path>
                                        <path d="M20 7h-2"></path>
                                        <path d="M22 19h-8"></path>
                                        <path d="M16 17a2 2 0 1 0 0 4 2 2 0 0 0 0-4z"></path>
                                    </svg>
                                    <span id="file-size">0 MB</span>
                                </div>
                                <div class="flex items-center gap-2">
                                    <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                                        <circle cx="12" cy="12" r="10"></circle>
                                        <polyline points="12 6 12 12 16 14"></polyline>
                                    </svg>
                                    <span id="quality-info">1080p @ 30fps</span>
                                </div>
                            </div>
                        </div>
                        <button id="settings-toggle" class="p-2 hover:bg-gray-100 rounded-lg transition-colors">
                            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                                <path d="M12.22 2h-.44a2 2 0 0 0-2 2v.18a2 2 0 0 1-1 1.73l-.43.25a2 2 0 0 1-2 0l-.15-.08a2 2 0 0 0-2.73.73l-.23.46a2 2 0 0 0 .73 2.73l.15.1a2 2 0 0 1 1 1.72v.51a2 2 0 0 1-1 1.74l-.15.09a2 2 0 0 0-.73 2.73l.23.46a2 2 0 0 0 2.73.73l.15-.08a2 2 0 0 1 2 0l.43.25a2 2 0 0 1 1 1.73V20a2 2 0 0 0 2 2h.44a2 2 0 0 0 2-2v-.18a2 2 0 0 1 1-1.73l.43-.25a2 2 0 0 1 2 0l.15.08a2 2 0 0 0 2.73-.73l.23-.46a2 2 0 0 0-.73-2.73l-.15-.1a2 2 0 0 1-1-1.72v-.51a2 2 0 0 1 1-1.74l.15-.09a2 2 0 0 0 .73-2.73l-.23-.46a2 2 0 0 0-2.73-.73l-.15.08a2 2 0 0 1-2 0l-.43-.25a2 2 0 0 1-1-1.73V4a2 2 0 0 0-2-2z"></path>
                                <circle cx="12" cy="12" r="3"></circle>
                            </svg>
                        </button>
                    </div>
                </div>

                <!-- Recording Controls & Settings -->
                <div class="bg-white rounded-xl shadow-md border border-gray-200 p-6">
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                        <!-- Left Column - Main Controls -->
                        <div class="space-y-6">
                            <h3 class="font-semibold text-gray-800 text-lg">Controls</h3>
                            <div class="flex gap-4">
                                <button id="start-btn" class="control-button flex-1 flex items-center justify-center gap-2 px-4 py-3 bg-blue-600 hover:bg-blue-700 text-white rounded-lg font-medium shadow-lg">
                                    <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                                        <polygon points="5 3 19 12 5 21 5 3"></polygon>
                                    </svg>
                                    Start Recording
                                </button>
                                <button id="pause-btn" class="control-button flex-1 flex items-center justify-center gap-2 px-4 py-3 bg-yellow-600 hover:bg-yellow-700 text-white rounded-lg font-medium shadow-lg hidden">
                                    <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                                        <rect x="6" y="4" width="4" height="16"></rect>
                                        <rect x="14" y="4" width="4" height="16"></rect>
                                    </svg>
                                    Pause
                                </button>
                                <button id="stop-btn" class="control-button flex-1 flex items-center justify-center gap-2 px-4 py-3 bg-red-600 hover:bg-red-700 text-white rounded-lg font-medium shadow-lg hidden">
                                    <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                                        <rect x="3" y="3" width="18" height="18" rx="2" ry="2"></rect>
                                    </svg>
                                    Stop
                                </button>
                            </div>
                            
                            <!-- Audio Controls -->
                            <div class="space-y-4 pt-4">
                                <div class="flex items-center justify-between p-4 bg-gray-50 rounded-lg">
                                    <div class="flex items-center gap-3">
                                        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-blue-600" id="system-audio-icon">
                                            <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
                                            <path d="M19.07 4.93a10 10 0 0 1 0 14.14"></path>
                                            <path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path>
                                        </svg>
                                        <span class="font-medium">System Audio</span>
                                    </div>
                                    <label class="relative inline-flex items-center cursor-pointer">
                                        <input type="checkbox" id="system-audio-toggle" class="sr-only peer" checked>
                                        <div class="w-12 h-6 bg-gray-300 peer-focus:outline-none peer-focus:ring-2 peer-focus:ring-blue-300 rounded-full peer peer-checked:bg-blue-600 after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border after:border-gray-300 after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:after:translate-x-full peer-checked:after:border-white"></div>
                                    </label>
                                </div>

                                <div class="flex items-center justify-between p-4 bg-gray-50 rounded-lg">
                                    <div class="flex items-center gap-3">
                                        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-green-600" id="mic-icon">
                                            <path d="M12 2a3 3 0 0 0-3 3v7a3 3 0 0 0 6 0V5a3 3 0 0 0-3-3z"></path>
                                            <path d="M19 10v2a7 7 0 0 1-14 0v-2"></path>
                                            <line x1="12" y1="19" x2="12" y2="22"></line>
                                        </svg>
                                        <span class="font-medium">Microphone</span>
                                    </div>
                                    <label class="relative inline-flex items-center cursor-pointer">
                                        <input type="checkbox" id="mic-toggle" class="sr-only peer" checked>
                                        <div class="w-12 h-6 bg-gray-300 peer-focus:outline-none peer-focus:ring-2 peer-focus:ring-green-300 rounded-full peer peer-checked:bg-green-600 after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border after:border-gray-300 after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:after:translate-x-full peer-checked:after:border-white"></div>
                                    </label>
                                </div>
                            </div>
                        </div>

                        <!-- Right Column - Settings -->
                        <div id="settings-panel" class="space-y-6 hidden md:block">
                            <h3 class="font-semibold text-gray-800 text-lg">Settings</h3>
                            <div class="space-y-4">
                                <div>
                                    <label for="quality-select" class="block text-sm font-medium text-gray-700 mb-2">Quality</label>
                                    <select id="quality-select" class="w-full p-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 disabled:opacity-50">
                                        <option value="720p">720p (HD)</option>
                                        <option value="1080p">1080p (Full HD)</option>
                                        <option value="1440p">1440p (2K)</option>
                                        <option value="4K">4K (Ultra HD)</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="frame-rate-select" class="block text-sm font-medium text-gray-700 mb-2">Frame Rate</label>
                                    <select id="frame-rate-select" class="w-full p-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 disabled:opacity-50">
                                        <option value="15">15 fps</option>
                                        <option value="24">24 fps</option>
                                        <option value="30">30 fps</option>
                                        <option value="60">60 fps</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="format-select" class="block text-sm font-medium text-gray-700 mb-2">Format</label>
                                    <select id="format-select" class="w-full p-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 disabled:opacity-50">
                                        <option value="webm">WebM (VP9 + Opus)</option>
                                        <option value="mp4">MP4 (H.264 + AAC)</option>
                                    </select>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Recorded Videos -->
                <div id="recordings-container" class="w-full bg-white rounded-xl shadow-md border border-gray-200 p-6 hidden">
                    <div class="flex items-center justify-between mb-4">
                        <h3 class="font-semibold text-gray-800 flex items-center gap-2 text-lg">
                            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                                <path d="M22 19a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h5l2 3h9a2 2 0 0 1 2 2z"></path>
                            </svg>
                            Recordings (<span id="recording-count">0</span>)
                        </h3>
                    </div>
                    <div id="recordings-list" class="space-y-4">
                        <!-- Recordings will be appended here -->
                    </div>
                </div>
            </div>
        </main>
        
        <!-- User Counter at the bottom -->
        <footer class="p-4 bg-gray-50 border-t border-gray-200 text-center text-sm text-gray-500">
            <p>Made with ❤️ for all screen recorders. Currently <span id="user-count" class="font-bold text-gray-800">0</span> users online!</p>
        </footer>

    </div>

    <!-- Firebase SDKs -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, onSnapshot, setDoc, getDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Firebase Initialization and User Counter Logic
        const userCountElement = document.getElementById('user-count');

        try {
            // These global variables are provided by the Canvas environment.
            const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
            const firebaseConfig = JSON.parse(typeof __firebase_config !== 'undefined' ? __firebase_config : '{}');
            const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;
            
            if (Object.keys(firebaseConfig).length > 0) {
                const app = initializeApp(firebaseConfig);
                const db = getFirestore(app);
                const auth = getAuth(app);
                
                // Use a fixed document ID for the counter
                const countDocRef = doc(db, `artifacts/${appId}/public/data/user_count`, 'visitorCount');

                const initializeCounter = async () => {
                    if (initialAuthToken) {
                        try {
                            await signInWithCustomToken(auth, initialAuthToken);
                        } catch (error) {
                            console.error("Error signing in with custom token, signing in anonymously.", error);
                            await signInAnonymously(auth);
                        }
                    } else {
                        await signInAnonymously(auth);
                    }
                    
                    const docSnap = await getDoc(countDocRef);
                    if (!docSnap.exists()) {
                        await setDoc(countDocRef, { count: 0 }, { merge: true });
                    }
                };

                onSnapshot(countDocRef, (docSnap) => {
                    const data = docSnap.data();
                    if (data && typeof data.count === 'number') {
                        userCountElement.textContent = data.count;
                    } else {
                        userCountElement.textContent = '0';
                    }
                }, (error) => {
                    console.error("Error fetching user count:", error);
                    userCountElement.textContent = '...';
                });
                
                window.onload = async () => {
                    await initializeCounter();
                    const docSnap = await getDoc(countDocRef);
                    const currentCount = docSnap.data()?.count || 0;
                    await setDoc(countDocRef, { count: currentCount + 1 }, { merge: true });
                };
                
            } else {
                console.warn("Firebase config not found. User counter is disabled.");
                userCountElement.textContent = 'N/A';
            }

        } catch (error) {
            console.error("Failed to initialize Firebase:", error);
            userCountElement.textContent = 'Error';
        }
    </script>
    
    <script>
        // DOM Elements
        const startBtn = document.getElementById('start-btn');
        const pauseBtn = document.getElementById('pause-btn');
        const stopBtn = document.getElementById('stop-btn');
        const statusDot = document.getElementById('status-dot');
        const statusText = document.getElementById('status-text');
        const recordingStats = document.getElementById('recording-stats');
        const fileSizeSpan = document.getElementById('file-size');
        const qualityInfoSpan = document.getElementById('quality-info');
        const qualitySelect = document.getElementById('quality-select');
        const frameRateSelect = document.getElementById('frame-rate-select');
        const formatSelect = document.getElementById('format-select');
        const recordingsContainer = document.getElementById('recordings-container');
        const recordingsList = document.getElementById('recordings-list');
        const recordingCount = document.getElementById('recording-count');
        const micToggle = document.getElementById('mic-toggle');
        const systemAudioToggle = document.getElementById('system-audio-toggle');
        const messageContainer = document.getElementById('message-container');
        const messageBox = document.getElementById('message-box');
        const messageText = document.getElementById('message-text');
        const settingsToggle = document.getElementById('settings-toggle');
        const settingsPanel = document.getElementById('settings-panel');

        // Global Variables
        let mediaRecorder;
        let screenStream;
        let audioStream;
        let combinedStream;
        let chunks = [];
        let isRecording = false;
        let isPaused = false;
        let recordingTime = 0;
        let intervalId;
        const recordedBlobs = [];
        const qualityBitrates = {
            '720p': 3000000,
            '1080p': 5000000,
            '1440p': 10000000,
            '4K': 20000000,
        };
        const qualityLabels = {
            '720p': { width: 1280, height: 720 },
            '1080p': { width: 1920, height: 1080 },
            '1440p': { width: 2560, height: 1440 },
            '4K': { width: 3840, height: 2160 },
        };

        // Utility Functions
        const formatTime = (seconds) => {
            const h = Math.floor(seconds / 3600);
            const m = Math.floor((seconds % 3600) / 60);
            const s = seconds % 60;
            return `${h > 0 ? h.toString().padStart(2, '0') + ':' : ''}${m.toString().padStart(2, '0')}:${s.toString().padStart(2, '0')}`;
        };

        const formatFileSize = (bytes) => {
            if (bytes < 1024) return `${bytes.toFixed(0)} B`;
            if (bytes < 1024 * 1024) return `${(bytes / 1024).toFixed(1)} KB`;
            if (bytes < 1024 * 1024 * 1024) return `${(bytes / 1024 / 1024).toFixed(1)} MB`;
            return `${(bytes / 1024 / 1024 / 1024).toFixed(2)} GB`;
        };
        
        const showMessage = (type, text) => {
            messageContainer.classList.remove('hidden');
            messageBox.className = `p-4 rounded-lg flex items-center justify-between transition-colors ${
                type === 'success' ? 'bg-green-100 text-green-700' :
                type === 'info' ? 'bg-blue-100 text-blue-700' :
                'bg-red-100 text-red-700'
            }`;
            messageText.textContent = text;
        };

        // UI State Updates
        const updateUIForRecording = (state) => {
            isRecording = state;
            startBtn.classList.toggle('hidden', state);
            pauseBtn.classList.toggle('hidden', !state);
            stopBtn.classList.toggle('hidden', !state);
            micToggle.disabled = state;
            systemAudioToggle.disabled = state;
            qualitySelect.disabled = state;
            frameRateSelect.disabled = state;
            formatSelect.disabled = state;
            recordingStats.classList.toggle('hidden', !state);
            if (state) {
                statusDot.className = 'w-3 h-3 rounded-full bg-red-500 animate-pulse-red';
            } else {
                statusDot.className = 'w-3 h-3 rounded-full bg-gray-400';
                statusText.textContent = `READY 00:00`;
            }
        };

        const updateUIForPause = (state) => {
            isPaused = state;
            if (state) {
                pauseBtn.textContent = 'Resume';
                statusDot.className = 'w-3 h-3 rounded-full bg-yellow-500';
                statusText.textContent = `PAUSED ${formatTime(recordingTime)}`;
            } else {
                pauseBtn.textContent = 'Pause';
                statusDot.className = 'w-3 h-3 rounded-full bg-red-500 animate-pulse-red';
                statusText.textContent = `REC ${formatTime(recordingTime)}`;
            }
        };

        const updateRecordingsList = () => {
            recordingCount.textContent = recordedBlobs.length;
            recordingsList.innerHTML = '';
            if (recordedBlobs.length > 0) {
                recordingsContainer.classList.remove('hidden');
            } else {
                recordingsContainer.classList.add('hidden');
            }
            
            recordedBlobs.forEach((recording, index) => {
                const recordingEl = document.createElement('div');
                recordingEl.className = 'border border-gray-200 rounded-lg p-4 hover:bg-gray-50 transition-colors';
                recordingEl.innerHTML = `
                    <div class="flex flex-col md:flex-row md:items-center md:justify-between mb-3">
                        <div>
                            <h4 class="font-medium text-gray-800 break-all">${recording.name}</h4>
                            <div class="flex flex-wrap items-center gap-x-4 gap-y-1 text-sm text-gray-600 mt-1">
                                <span>${recording.timestamp.toLocaleString()}</span>
                                <span>Duration: ${formatTime(recording.duration)}</span>
                                <span>Size: ${formatFileSize(recording.size)}</span>
                                <span>${recording.quality} @ ${recording.frameRate}fps</span>
                                <span class="text-blue-600 font-bold">${recording.format.toUpperCase()}</span>
                            </div>
                        </div>
                        <div class="flex gap-2 mt-4 md:mt-0">
                            <button onclick="downloadRecording(${index})" class="p-2 text-blue-600 hover:bg-blue-50 rounded-lg transition-colors" title="Download">
                                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                                    <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
                                    <polyline points="7 10 12 15 17 10"></polyline>
                                    <line x1="12" y1="15" x2="12" y2="3"></line>
                                </svg>
                            </button>
                            <button onclick="deleteRecording(${index})" class="p-2 text-red-600 hover:bg-red-50 rounded-lg transition-colors" title="Delete">
                                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                                    <polyline points="3 6 5 6 21 6"></polyline>
                                    <path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path>
                                    <line x1="10" y1="11" x2="10" y2="17"></line>
                                    <line x1="14" y1="11" x2="14" y2="17"></line>
                                </svg>
                            </button>
                        </div>
                    </div>
                    <video src="${recording.url}" controls class="w-full max-h-48 bg-black rounded border"></video>
                `;
                recordingsList.appendChild(recordingEl);
            });
        };

        // Main Functions
        const startRecording = async () => {
            try {
                const selectedQuality = qualitySelect.value;
                const selectedFrameRate = parseInt(frameRateSelect.value, 10);
                const selectedFormat = formatSelect.value;
                
                const displayMediaOptions = {
                    video: {
                        width: { ideal: qualityLabels[selectedQuality].width },
                        height: { ideal: qualityLabels[selectedQuality].height },
                        frameRate: { ideal: selectedFrameRate }
                    },
                    audio: systemAudioToggle.checked
                };
                
                screenStream = await navigator.mediaDevices.getDisplayMedia(displayMediaOptions);
                
                if (micToggle.checked) {
                    try {
                        audioStream = await navigator.mediaDevices.getUserMedia({ audio: true });
                    } catch (err) {
                        showMessage('error', 'Microphone access denied. Recording without mic audio.');
                        audioStream = null;
                    }
                }

                combinedStream = new MediaStream();
                screenStream.getVideoTracks().forEach(track => combinedStream.addTrack(track));
                if (systemAudioToggle.checked) {
                     screenStream.getAudioTracks().forEach(track => combinedStream.addTrack(track));
                }
                if (micToggle.checked && audioStream) {
                    audioStream.getAudioTracks().forEach(track => combinedStream.addTrack(track));
                }

                const mimeTypes = {
                    'webm': 'video/webm;codecs=vp9,opus',
                    'mp4': 'video/mp4;codecs=avc1.424028,mp4a.40.2'
                };
                
                let mimeType = mimeTypes[selectedFormat];
                if (!MediaRecorder.isTypeSupported(mimeType)) {
                    if (selectedFormat === 'webm') {
                        mimeType = 'video/webm;codecs=vp8,opus';
                    } else if (selectedFormat === 'mp4') {
                        showMessage('error', 'MP4 recording is not supported on this browser. Please select WebM.');
                        updateUIForRecording(false);
                        stopStreams();
                        return;
                    }
                }
                
                const options = {
                    mimeType: mimeType,
                    videoBitsPerSecond: qualityBitrates[selectedQuality],
                };
                
                mediaRecorder = new MediaRecorder(combinedStream, options);
                
                mediaRecorder.ondataavailable = (event) => {
                    if (event.data && event.data.size > 0) {
                        chunks.push(event.data);
                    }
                };
                
                mediaRecorder.onstop = () => {
                    const blob = new Blob(chunks, { type: mediaRecorder.mimeType });
                    const now = new Date();
                    
                    // Generate a more descriptive filename
                    const tabName = document.title.replace(/[^a-z0-9]/gi, '_').toLowerCase();
                    const timestamp = now.toISOString().slice(0, 19).replace(/[:-]/g, '');
                    const recordingName = `${tabName}_${timestamp}`;

                    recordedBlobs.push({
                        blob,
                        url: URL.createObjectURL(blob),
                        timestamp: now,
                        duration: recordingTime,
                        size: blob.size,
                        quality: selectedQuality,
                        frameRate: selectedFrameRate,
                        format: selectedFormat,
                        name: recordingName
                    });
                    chunks = [];
                    updateUIForRecording(false);
                    updateRecordingsList();
                    stopStreams();
                    showMessage('success', 'Recording stopped. Video saved.');
                };
                
                mediaRecorder.start(100);
                updateUIForRecording(true);
                updateUIForPause(false);
                recordingTime = 0;
                intervalId = setInterval(() => {
                    recordingTime++;
                    statusText.textContent = `REC ${formatTime(recordingTime)}`;
                    const estimatedSize = (recordingTime * qualityBitrates[selectedQuality]) / 8;
                    fileSizeSpan.textContent = formatFileSize(estimatedSize);
                    qualityInfoSpan.textContent = `${selectedQuality} @ ${selectedFrameRate}fps`;
                }, 1000);

                screenStream.getVideoTracks()[0].onended = stopRecording;

                showMessage('info', 'Recording started! The browser\'s native dialog lets you choose what to capture.');
            } catch (error) {
                console.error('Error starting recording:', error);
                showMessage('error', 'Failed to start recording. Please grant permissions.');
                updateUIForRecording(false);
                stopStreams();
            }
        };

        const pauseRecording = () => {
            if (!isRecording) return;
            if (isPaused) {
                mediaRecorder.resume();
                clearInterval(intervalId);
                intervalId = setInterval(() => {
                    recordingTime++;
                    statusText.textContent = `REC ${formatTime(recordingTime)}`;
                    const selectedQuality = qualitySelect.value;
                    const estimatedSize = (recordingTime * qualityBitrates[selectedQuality]) / 8;
                    fileSizeSpan.textContent = formatFileSize(estimatedSize);
                }, 1000);
                updateUIForPause(false);
                showMessage('info', 'Recording resumed.');
            } else {
                mediaRecorder.pause();
                clearInterval(intervalId);
                updateUIForPause(true);
                showMessage('info', 'Recording paused.');
            }
        };

        const stopRecording = () => {
            if (!isRecording) return;
            mediaRecorder.stop();
            clearInterval(intervalId);
        };

        const stopStreams = () => {
            if (screenStream) {
                screenStream.getTracks().forEach(track => track.stop());
                screenStream = null;
            }
            if (audioStream) {
                audioStream.getTracks().forEach(track => track.stop());
                audioStream = null;
            }
        };

        const downloadRecording = (index) => {
            const recording = recordedBlobs[index];
            if (recording) {
                const a = document.createElement('a');
                a.href = recording.url;
                a.download = `${recording.name}.${recording.format}`;
                document.body.appendChild(a);
                a.click();
                document.body.removeChild(a);
                showMessage('success', `Downloaded "${recording.name}.${recording.format}"`);
            }
        };

        const deleteRecording = (index) => {
            if (index >= 0 && index < recordedBlobs.length) {
                URL.revokeObjectURL(recordedBlobs[index].url);
                recordedBlobs.splice(index, 1);
                updateRecordingsList();
                showMessage('success', 'Recording deleted.');
            }
        };

        // Event Listeners
        startBtn.addEventListener('click', startRecording);
        pauseBtn.addEventListener('click', pauseRecording);
        stopBtn.addEventListener('click', stopRecording);
        
        settingsToggle.addEventListener('click', () => {
            settingsPanel.classList.toggle('hidden');
        });

    </script>
</body>
</html>
