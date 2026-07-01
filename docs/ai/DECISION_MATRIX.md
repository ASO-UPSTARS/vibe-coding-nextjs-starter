# Decision Matrix

When multiple solutions exist, always choose the following.

| Problem         | Solution              |
| --------------- | --------------------- |
| HTTP (Frontend) | fetch                 |
| HTTP (Backend)  | node-fetch            |
| Validation      | Zod                   |
| Dates           | date-fns              |
| UI Global State | React Context         |
| UI Styling      | Tailwind CSS          |
| UI Icons        | Lucide                |
| UI Tables       | Custom Component      |
| UI Charts       | Recharts              |
| Testing (Unit)  | node:test             |
| Testing (E2E)   | Playwright            |
| Package Manager | npm                   |
| Class names     | clsx + tailwind-merge |
| Schema sharing  | Zod                   |

# DB

Database setup, seed or migrations should happen only in Next.js instrumentation (/src/instrumentation.ts)
