# ディレクトリ構成

```text
study-tracker/
├── prisma/
│   ├── schema.prisma
│   └── seed.ts
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   │   ├── login/page.tsx
│   │   │   └── register/page.tsx
│   │   ├── (app)/
│   │   │   ├── dashboard/page.tsx
│   │   │   ├── records/
│   │   │   │   ├── page.tsx
│   │   │   │   ├── new/page.tsx
│   │   │   │   └── [id]/edit/page.tsx
│   │   │   ├── subjects/page.tsx
│   │   │   ├── goals/page.tsx
│   │   │   └── stats/page.tsx
│   │   └── api/
│   │       ├── auth/[...nextauth]/route.ts
│   │       ├── records/route.ts
│   │       ├── records/[id]/route.ts
│   │       ├── subjects/route.ts
│   │       ├── subjects/[id]/route.ts
│   │       └── goals/route.ts
│   ├── components/
│   │   ├── ui/
│   │   ├── layout/
│   │   └── charts/
│   ├── lib/
│   │   ├── prisma.ts
│   │   ├── auth.ts
│   │   └── validations.ts
│   └── types/
│       └── index.ts
├── .env
├── package.json
└── tsconfig.json
```
