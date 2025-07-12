# react-native-tailwind-supabase-starter

A starter template for building React Native apps using Expo, Tailwind CSS (via NativeWind), and Supabase for backend services.

## Features

- **React Native** with Expo for fast cross-platform development
- **Tailwind CSS** utility classes via [NativeWind](https://www.nativewind.dev/)
- **Supabase** integration for authentication, database, and storage
- Pre-configured for iOS, Android, and Web

## Getting Started

1. **Install dependencies** (using pnpm is recommended):

   ```bash
   pnpm install
   # or
   npm install
   ```

2. **Set up environment variables**

   - Copy `.env.example` to `.env` and fill in your Supabase credentials:
     ```bash
     cp .env.example .env
     # Edit .env with your Supabase URL and anon key
     ```

3. **Start the app**

   ```bash
   pnpm start
   # or
   npm run start
   ```

   You can open the app in a development build, Android emulator, iOS simulator, or Expo Go.

4. **Using Tailwind CSS**

   - Utility classes are available via [NativeWind](https://www.nativewind.dev/quick-starts/expo).
   - Edit `tailwind.config.js` to customize your design system.

5. **Using Supabase**

   - Supabase is pre-configured in `lib/supabase.ts`.
   - Use the Supabase client for authentication, database, and storage operations.

## Resetting the Project

To start with a blank app directory:

```bash
pnpm run reset-project
```

## Learn more

- [Expo documentation](https://docs.expo.dev/)
- [NativeWind docs](https://www.nativewind.dev/)
- [Supabase docs](https://supabase.com/docs)

## Join the community

Join our community of developers creating universal apps.

- [Expo on GitHub](https://github.com/expo/expo): View our open source platform and contribute.
- [Discord community](https://chat.expo.dev): Chat with Expo users and ask questions.
