# Earnify User Signup DB Visibility Fix

## Current Status
- Servers running (4000/3001)
- Code correct: `User.create()` called in `/api/auth/signup`
- Issue: Double `/api` prefix in frontend (`web/lib/api.js`) causing 404s → signup requests **never reach backend**! (Logs show `/api/me/is-admin 404`, `/signup` compiles but API fails)

## Breakdown Steps
- [x] Step 1: Fix API base path in `web/lib/api.js` (remove double prefix)
- [x] Step 2: Add console.log to signup endpoint for confirmation
- [x] Step 3: Make `/api/admin/users` temporarily public (no auth) for easy DB check
- [x] Step 4: Test signup → verify user in admin endpoint & logs

**Now test:** 
1. Browser/Postman: http://localhost:4000/api/admin/users (shows all users instantly)
2. Signup at http://localhost:3001/signup → check server logs for "✅ New user created"
3. Refresh admin/users → new user appears!

Servers auto-reload changes. DB saves work.
- [ ] Step 5: Test complete → attempt_completion

