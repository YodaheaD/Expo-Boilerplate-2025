# Expo Boilerplate with NativeWind & TypeScript

A modern React Native boilerplate built with **Expo Router**, **NativeWind (Tailwind CSS)**, and **TypeScript**. This template provides a solid foundation for building cross-platform mobile applications with a clean, maintainable codebase.

## 🚀 Features

- ✅ **Expo SDK 54** - Latest Expo framework
- ✅ **Expo Router** - File-based routing system
- ✅ **NativeWind v2** - Tailwind CSS for React Native
- ✅ **TypeScript** - Type-safe development
- ✅ **Tab Navigation** - Pre-configured tab-based navigation
- ✅ **Theming Support** - Light/dark mode theming system
- ✅ **Custom Components** - Reusable themed components
- ✅ **Cross-platform** - iOS, Android, and Web support

## 📱 Preview

The app includes a tab-based navigation with:
- **Tab One**: Main screen with NativeWind styling examples
- **Tab Two**: Secondary screen
- **Modal**: Example modal implementation

## 🛠️ Prerequisites

- Node.js (v18 or newer)
- npm or yarn
- Expo CLI: `npm install -g @expo/cli`
- For iOS: Xcode (macOS only)
- For Android: Android Studio

## 🚨 Important: NativeWind Version

> **⚠️ Critical Notice**: This project uses **NativeWind v2.0.11** instead of the latest v4.x because NativeWind v4 has compatibility issues with Expo Router that cause Babel configuration conflicts.

**Do NOT upgrade to NativeWind v4** until the compatibility issues are resolved. The current setup with v2.0.11 provides stable functionality.

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd your-project-name
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   # or
   npx expo start
   ```

4. **Run on specific platforms**
   ```bash
   # iOS
   npm run ios
   
   # Android
   npm run android
   
   # Web
   npm run web
   ```

## 🎨 NativeWind Usage

This project is configured with NativeWind v2, allowing you to use Tailwind CSS classes directly in your React Native components:

```tsx
export default function MyComponent() {
  return (
    <View className="flex-1 items-center justify-center bg-white">
      <Text className="text-xl font-bold text-gray-800">
        Hello NativeWind!
      </Text>
      <View className="mt-4 px-6 py-3 bg-blue-500 rounded-lg">
        <Text className="text-white font-medium">Button</Text>
      </View>
    </View>
  );
}
```

### Available Utility Classes

NativeWind supports most Tailwind CSS utility classes including:
- **Layout**: `flex`, `absolute`, `relative`, etc.
- **Flexbox**: `items-center`, `justify-center`, `flex-1`, etc.
- **Spacing**: `m-4`, `p-6`, `mx-auto`, etc.
- **Sizing**: `w-full`, `h-screen`, `w-1/2`, etc.
- **Typography**: `text-lg`, `font-bold`, `text-center`, etc.
- **Colors**: `bg-blue-500`, `text-red-600`, etc.
- **Borders**: `border`, `rounded-lg`, `border-gray-300`, etc.

## 📁 Project Structure

```
├── app/                    # Expo Router pages
│   ├── (tabs)/            # Tab navigation group
│   │   ├── _layout.tsx    # Tab layout configuration
│   │   ├── index.tsx      # Tab One screen
│   │   └── two.tsx        # Tab Two screen
│   ├── _layout.tsx        # Root layout
│   ├── +html.tsx          # HTML template for web
│   ├── +not-found.tsx     # 404 page
│   └── modal.tsx          # Modal screen
├── components/            # Reusable components
│   ├── Themed.tsx         # Themed components (Text, View)
│   ├── EditScreenInfo.tsx # Welcome screen component
│   └── ...
├── constants/             # App constants
│   └── Colors.ts          # Color definitions
├── assets/               # Static assets
│   ├── fonts/            # Custom fonts
│   └── images/           # Images and icons
└── babel.config.js       # Babel configuration
└── tailwind.config.js    # Tailwind configuration
└── nativewind.d.ts       # NativeWind type definitions
```

## ⚙️ Configuration Files

### babel.config.js
```javascript
module.exports = function (api) {
  api.cache(true);
  return {
    presets: ['babel-preset-expo'],
    plugins: ["nativewind/babel"],
  };
};
```

### tailwind.config.js
```javascript
module.exports = {
  content: [
    "./App.{js,jsx,ts,tsx}", 
    "./app/**/*.{js,jsx,ts,tsx}", 
    "./components/**/*.{js,jsx,ts,tsx}"
  ],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

## 🌙 Theming

The project includes a theming system that supports light and dark modes:

```tsx
import { Text, View } from '@/components/Themed';

// These components automatically adapt to the current theme
<View className="flex-1">
  <Text className="text-lg">This text adapts to theme</Text>
</View>
```

## 🚀 Building for Production

### Development Build
```bash
npx expo install --fix
npx eas build --profile development --platform all
```

### Production Build
```bash
# iOS
npx eas build --platform ios

# Android
npx eas build --platform android

# Web
npx expo export --platform web
```

## 🔧 Troubleshooting

### Common Issues

1. **Babel Plugin Error**: If you see `.plugins is not a valid Plugin property`:
   - Ensure you're using NativeWind v2.0.11, not v4.x
   - Clear Metro cache: `npx expo start --clear`

2. **NativeWind Classes Not Working**:
   - Verify `nativewind/babel` plugin is in babel.config.js
   - Check that file paths in tailwind.config.js are correct
   - Restart the development server

3. **TypeScript Errors**:
   - Ensure `nativewind.d.ts` exists with the reference types
   - Run `npx expo install --fix` to fix version mismatches

### Clearing Cache
```bash
# Clear all caches
npx expo start --clear

# Clear npm cache
npm cache clean --force

# Clear Metro cache specifically
npx metro-cache clear
```

## 📚 Learn More

- [Expo Documentation](https://docs.expo.dev/)
- [Expo Router Documentation](https://expo.github.io/router/)
- [NativeWind Documentation](https://www.nativewind.dev/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [React Native Documentation](https://reactnative.dev/)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Expo Team](https://expo.dev/) for the amazing development platform
- [NativeWind Team](https://www.nativewind.dev/) for bringing Tailwind CSS to React Native
- [Tailwind CSS](https://tailwindcss.com/) for the utility-first CSS framework

---

**Happy Coding!** 🎉
