# Live Coding Interview Challenge

## Setup

```bash
npm install
npm run dev
```

## Your Task

Build a protected weather dashboard page with the following requirements:

### 1. Create a Weather API Route

- Create an API route at `/api/weather`
- Return dummy weather data (JSON format)
- Include: temperature, city

### 2. Create a Protected Dashboard Route

- Create a new route at `/dashboard`
- Fetch and display the weather data from your API
- Styling isnt important, just something minimal

### 3. Implement Simple Auth Protection

Since we don't have time for full authentication, use this quick approach:

**Create a simple "login" mechanism:**

- Add a login route at `/login`
- On "login", set a cookie or store a flag (e.g., `isAuthenticated=true`)
- Protect `/dashboard` by checking for this flag
- Redirect to `/login` if not authenticated
- Add a logout button on the dashboard

**Suggested implementation:**

- Use SvelteKit's `cookies` API in `+page.server.ts` for server-side protection
- Or use a simple session check with `locals` in hooks
- Keep it minimal - just demonstrate the protection pattern

### Success Criteria

1. ✅ API returns mock weather data
2. ✅ Dashboard fetches and displays the data
3. ✅ Unauthenticated users cannot access dashboard
4. ✅ Users can "login" and "logout"
5. ✅ Code is clean and demonstrates understanding of SvelteKit routing
