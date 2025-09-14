# Buyer Lead App

A modern web application for managing buyer leads in the real estate industry. Built with Next.js, this app allows users to create, view, update, and manage buyer leads with features like filtering, import/export, and lead history tracking.

## Features

- **Lead Management**: Create, read, update, and delete buyer leads
- **Advanced Filtering**: Filter leads by city, property type, budget, status, and more
- **Import/Export**: Import leads from CSV files and export data
- **Lead History**: Track changes and updates to leads
- **Authentication**: Secure login system for users
- **Responsive Design**: Mobile-friendly interface built with Tailwind CSS
- **Real-time Updates**: Automatic UI updates with Next.js App Router

## Tech Stack

- **Frontend**: Next.js 15, React 19, TypeScript
- **Styling**: Tailwind CSS
- **Database**: Prisma ORM with SQLite
- **Validation**: Zod
- **Testing**: Vitest
- **Linting**: ESLint
- **CSV Handling**: PapaParse, json2csv

## Prerequisites

- Node.js 18+ (recommended)
- npm, yarn, pnpm, or bun

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd buyer-lead-app
   ```

2. Install dependencies:
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   # or
   bun install
   ```

3. Set up the database:
   ```bash
   npx prisma generate
   npx prisma db push
   ```

## Running the Application

1. Start the development server:
   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   # or
   bun dev
   ```

2. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Database

This project uses Prisma with SQLite for the database. The schema includes:

- **User**: User accounts with authentication
- **Buyer**: Lead information with detailed properties
- **BuyerHistory**: Audit trail for lead changes

To run database migrations:
```bash
npx prisma migrate dev
```

To view the database:
```bash
npx prisma studio
```

## Testing

Run tests with:
```bash
npx vitest
```

## Linting

Check code quality with:
```bash
npm run lint
```

## Building for Production

Build the application:
```bash
npm run build
```

Start the production server:
```bash
npm run start
```

## Deployment

### Vercel (Recommended)

1. Push your code to GitHub
2. Connect your repository to [Vercel](https://vercel.com)
3. Vercel will automatically detect Next.js and deploy

### Manual Deployment

Build and deploy the application to any platform supporting Node.js applications.

## Project Structure

```
buyer-lead-app/
├── prisma/
│   ├── schema.prisma          # Database schema
│   └── migrations/            # Database migrations
├── public/                    # Static assets
├── src/
│   ├── app/                   # Next.js App Router pages
│   │   ├── api/               # API routes
│   │   ├── buyers/            # Buyer management pages
│   │   └── login/             # Authentication page
│   ├── components/            # Reusable React components
│   ├── lib/                   # Utility functions and configurations
│   └── tests/                 # Test files
├── scripts/                   # Utility scripts
└── package.json               # Dependencies and scripts
```

## API Endpoints

- `GET/POST /api/buyers` - List and create buyers
- `GET/PUT/DELETE /api/buyers/[id]` - Manage individual buyers
- `GET/POST /api/buyers/export` - Export buyers data
- `POST /api/buyers/import` - Import buyers from CSV
- `POST /api/auth/login` - User authentication

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests and linting
5. Submit a pull request

## License

This project is private and proprietary.
