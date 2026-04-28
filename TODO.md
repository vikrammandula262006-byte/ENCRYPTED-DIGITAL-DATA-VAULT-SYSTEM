# IndexedDB Unlimited Storage Migration

## Phase 1: admin-panel.html (Current)
```
[ ] 1. Clean 72 'Asc' corruptions (CSS/JS/SVG)
[ ] 2. IndexedDB setup (datavault_db v1): 
       - users (userId PK, permissions object)
       - files (fileId PK, userId, name, size, data)
       - settings (key PK, value)
[ ] 3. Migrate localStorage → IndexedDB (one-time)
[ ] 4. DELETE user (cascade files)
[ ] 5. Per-user permissions UI (upload/download/delete toggles)
```

## Phase 2: Core Files Update
```
[ ] login.html, signup.html, dashboard.html → IndexedDB
[ ] File upload/download → IndexedDB blob storage
```

## Phase 3: Admin Features
```
[ ] Add new user form
[ ] Bulk user actions
[ ] Storage quota monitoring
```

Phase 1 approved - Starting cleanup
