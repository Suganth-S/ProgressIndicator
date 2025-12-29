# Progress Indicator

A modern Android application showcasing a custom animated circular progress indicator built with Jetpack Compose and Material Design 3.

## 📱 Overview

This project demonstrates a fully customizable circular progress indicator component that can be used to display progress, data usage, storage capacity, or any other metric. The component features smooth animations, customizable colors, and a clean Material Design 3 interface.

## ✨ Features

- **Custom Circular Progress Indicator**: A beautiful, animated circular progress component
- **Smooth Animations**: Animated transitions when progress values change (1-second duration)
- **Interactive Demo**: TextField input to dynamically change the progress value
- **Material Design 3**: Built with the latest Material Design 3 components and theming
- **Dark Mode Support**: Automatic dark/light theme support with dynamic colors (Android 12+)
- **Highly Customizable**: Extensive customization options for colors, sizes, text, and styling
- **Compose UI**: Built entirely with Jetpack Compose for modern Android development

## 🛠️ Technologies Used

- **Kotlin**: Primary programming language
- **Jetpack Compose**: Modern declarative UI framework
- **Material Design 3**: Latest Material Design components
- **Android Gradle Plugin**: 8.2.2
- **Kotlin**: 1.9.0
- **Compose Compiler**: 1.5.1
- **Minimum SDK**: 24 (Android 7.0)
- **Target SDK**: 34 (Android 14)
- **Compile SDK**: 34

## 📦 Dependencies

- `androidx.core:core-ktx:1.13.1`
- `androidx.lifecycle:lifecycle-runtime-ktx:2.8.6`
- `androidx.activity:activity-compose:1.9.2`
- `androidx.compose.ui:ui`
- `androidx.compose.ui:ui-graphics`
- `androidx.compose.ui:ui-tooling-preview`
- `androidx.compose.material3:material3`
- Compose BOM: `2023.08.00`

## 📁 Project Structure

```
ProgressIndicator/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/progressindicator/
│   │   │   │   ├── MainActivity.kt          # Main activity with demo UI
│   │   │   │   ├── CustomComponent.kt       # Custom progress indicator component
│   │   │   │   └── ui/theme/
│   │   │   │       ├── Theme.kt             # Material 3 theme configuration
│   │   │   │       ├── Color.kt             # Color definitions
│   │   │   │       └── Type.kt              # Typography definitions
│   │   │   ├── res/                         # Resources (drawables, values, etc.)
│   │   │   └── AndroidManifest.xml
│   │   ├── androidTest/                     # Instrumented tests
│   │   └── test/                            # Unit tests
│   └── build.gradle.kts                     # App-level build configuration
├── build.gradle.kts                         # Project-level build configuration
├── settings.gradle.kts                      # Project settings
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Android Studio Hedgehog (2023.1.1) or later
- JDK 8 or higher
- Android SDK with API level 34
- Gradle 8.2 or higher

## 💻 Usage

### Basic Implementation

The `CustomComponent` composable can be used in any Compose UI:

```kotlin
CustomComponent(
    foregroundIndicatorValue = 75  // Current progress value
)
```

### Customization Options

The component offers extensive customization:

```kotlin
CustomComponent(
    canvaSize = 300.dp,                                    // Overall component size
    foregroundIndicatorValue = 50,                         // Current value (0-100)
    maxForegroundIndicatorValue = 100,                    // Maximum value
    backgroundIndicatorColor = Color.Gray.copy(alpha = 0.1f),  // Background arc color
    backgroundIndicatorStrokeWidth = 100f,                // Background stroke width
    foregroundIndicatorColor = MaterialTheme.colorScheme.primary,  // Progress arc color
    foregroundIndicatorStrokeWidth = 100f,                // Progress stroke width
    bigTextFontSize = MaterialTheme.typography.headlineLarge.fontSize,  // Main text size
    bigTextColor = MaterialTheme.colorScheme.surface,     // Main text color
    bigTextSuffix = "GB",                                  // Suffix for main text
    smallText = "Remaining",                               // Label text
    smallTextColor = MaterialTheme.colorScheme.onSurface.copy(alpha = 0.3f),  // Label color
    smallTextFontSize = MaterialTheme.typography.headlineSmall.fontSize  // Label size
)
```

### Component Details

- **Progress Calculation**: The component calculates progress as `(value / maxValue) * 100`
- **Sweep Angle**: The arc is drawn from 150° to 390° (240° total arc), with the progress sweep angle calculated as `2.4 * percentage`
- **Animation**: All value changes are animated with a 1-second tween animation
- **Arc Drawing**: Uses Compose's `drawArc` with rounded stroke caps for a polished look

## 🎨 Component Architecture

### CustomComponent
The main composable that orchestrates the entire progress indicator:
- Manages state and animations
- Calculates progress percentages
- Handles value validation (clamps to max value)
- Renders the background and foreground arcs
- Displays embedded text elements

### backgroundIndicator
Extension function on `DrawScope` that draws the static background arc (always shows full range).

### foregroundIndicator
Extension function on `DrawScope` that draws the animated progress arc (shows current progress).

### EmbeddedElements
Composable that displays the text content inside the progress indicator:
- Label text (e.g., "Remaining")
- Value text with suffix (e.g., "50 GB")

## 🎯 Use Cases

This component is perfect for:
- **Storage/Data Usage**: Display remaining storage or data quota
- **Progress Tracking**: Show completion percentage for tasks
- **Metrics Display**: Visualize any numeric metric with a maximum value
- **Dashboard Widgets**: Create attractive dashboard components
- **Settings Screens**: Show usage statistics in settings

## 🔧 Customization Examples

### Storage Usage Indicator
```kotlin
CustomComponent(
    foregroundIndicatorValue = usedStorage,
    maxForegroundIndicatorValue = totalStorage,
    bigTextSuffix = "GB",
    smallText = "Used"
)
```

### Task Progress
```kotlin
CustomComponent(
    foregroundIndicatorValue = completedTasks,
    maxForegroundIndicatorValue = totalTasks,
    bigTextSuffix = "",
    smallText = "Completed"
)
```

### Custom Styling
```kotlin
CustomComponent(
    foregroundIndicatorValue = 80,
    foregroundIndicatorColor = Color(0xFF4CAF50),  // Green
    backgroundIndicatorColor = Color(0xFFE0E0E0),   // Light gray
    canvaSize = 400.dp,
    bigTextSuffix = "%"
)
```

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests
- Improve documentation

## 📝 Notes

- The component automatically handles value validation (values exceeding max are clamped)
- Animations use a 1-second duration for smooth transitions
- The component is fully responsive and works with different screen sizes
- Dark mode is automatically supported through Material Design 3 theming

---

**Built with ❤️ using Jetpack Compose and Material Design 3**

