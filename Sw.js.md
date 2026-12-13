# Sw.js  
const CACHE_NAME = "budget-offline-cache-v1";  
const ASSETS_TO_CACHE = [  
  "./",  
  "./index.html",  
  "./manifest.json"  
];  
  
// Installation : mise en cache des fichiers de l'application  
self.addEventListener("install", (event) => {  
  event.waitUntil(  
    caches.open(CACHE_NAME).then((cache) => cache.addAll(ASSETS_TO_CACHE))  
  );  
  self.skipWaiting();  
});  
  
// Activation : nettoyage des anciens caches si vous changez v1 -> v2  
self.addEventListener("activate", (event) => {  
  event.waitUntil(  
    caches.keys().then((keys) =>  
      Promise.all(  
        keys.filter((key) => key !== CACHE_NAME).map((key) => caches.delete(key))  
      )  
    )  
  );  
  self.clients.claim();  
});  
  
// Interception des requêtes : sert le cache en priorité hors ligne  
self.addEventListener("fetch", (event) => {  
  event.respondWith(  
    caches.match(event.request).then((cachedResponse) => {  
      return cachedResponse || fetch(event.request);  
    })  
  );  
});  
