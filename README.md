# InCart Project Architecture

## Table of Contents
- [Project Overview](#project-overview)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Architecture Patterns](#architecture-patterns)
- [Core Components](#core-components)
- [Feature Modules](#feature-modules)
- [Data Flow](#data-flow)
- [State Management](#state-management)
- [Navigation](#navigation)
- [Dependency Injection](#dependency-injection)
- [Configuration](#configuration)
- [Development Guidelines](#development-guidelines)

## Project Overview

InCart is a Flutter-based e-commerce mobile application that provides users with a comprehensive shopping experience. The app features product browsing, cart management, order processing, user authentication, and various e-commerce functionalities.

## Technology Stack

### Core Framework
- **Flutter SDK**: 3.5.1
- **Dart**: Latest stable version

### Key Dependencies
- **State Management**: flutter_bloc (9.1.1)
- **Dependency Injection**: get_it (8.2.0)
- **Navigation**: go_router (16.2.2)
- **Network**: dio (5.9.0)
- **Local Storage**: shared_preferences (2.5.3)
- **UI Framework**: flutter_screenutil (5.9.3)
- **Localization**: easy_localization (3.0.8)
- **Firebase**: firebase_core, firebase_messaging
- **Image Handling**: cached_network_image (3.4.1)
- **Maps**: google_maps_flutter (2.13.1)

## Project Structure

```
lib/
├── config/                 # Configuration files
│   ├── const/             # Constants and enums
│   ├── firebase/          # Firebase configuration
│   ├── flavors/           # App flavors (dev/prod)
│   ├── style/             # Styling (colors, text styles)
│   └── themes/            # App themes
├── core/                   # Core functionality
│   ├── caching/           # Cache management
│   ├── di/                # Dependency injection
│   ├── localization/      # Localization services
│   ├── logging/           # Logging utilities
│   ├── services/          # Core services
│   └── utils/             # Utility functions
├── features/               # Feature modules
│   ├── auth/              # Authentication
│   ├── home/              # Home screen and tabs
│   ├── products/          # Product management
│   ├── cart/              # Shopping cart
│   ├── addresses/         # Address management
│   ├── my_orders/         # Order history
│   ├── notifications/     # Push notifications
│   └── [other features]/  # Additional features
├── shared/                 # Shared components
│   ├── cubits/            # Shared state management
│   ├── dio_client/        # HTTP client setup
│   ├── extensions/        # Dart extensions
│   ├── models/            # Shared data models
│   ├── modules/           # Reusable modules
│   └── widgets/           # Shared UI components
└── main_app.dart          # App entry point
```

## Architecture Patterns

### 1. Feature-Based Architecture
The project follows a feature-based modular architecture where each feature is self-contained with its own:
- Data layer (APIs, repositories, models)
- Business logic layer (BLoC/Cubit)
- Presentation layer (screens, widgets)

### 2. Clean Architecture Principles
- **Separation of Concerns**: Clear distinction between data, business logic, and presentation layers
- **Dependency Inversion**: Higher-level modules don't depend on lower-level modules
- **Single Responsibility**: Each class has a single, well-defined purpose

### 3. BLoC Pattern
State management follows the BLoC (Business Logic Component) pattern using:
- **Cubits**: For simple state management
- **BLoCs**: For complex business logic with events
- **States**: Immutable state representations

## Core Components

### 1. Dependency Injection (`core/di/locator.dart`)
- Centralized service registration using GetIt
- Lazy initialization for performance
- Factory pattern for stateful services

### 2. HTTP Client (`shared/dio_client/`)
- Dio-based HTTP client with interceptors
- Centralized error handling
- Request/response logging
- Authentication token management

### 3. Routing (`core/services/routing/`)
- GoRouter-based declarative routing
- Type-safe navigation
- Route guards for authentication
- Deep linking support

### 4. Caching (`core/caching/`)
- SharedPreferences wrapper
- Type-safe cache operations
- Cache invalidation strategies

## Feature Modules

### Authentication (`features/auth/`)
- Login/Register functionality
- OTP verification
- Session management
- User profile management

### Home (`features/home/`)
- Multi-tab home screen
- Product discovery
- Search functionality
- Category browsing

### Products (`features/products/`)
- Product listing and details
- Search and filtering
- Favorites management
- Product reviews

### Cart (`features/cart/`)
- Shopping cart management
- Order processing
- Checkout flow
- Payment integration

### Orders (`features/my_orders/`)
- Order history
- Order tracking
- Order details
- Reorder functionality

## Data Flow

```mermaid
graph TB
    A[UI Widget] --> B[BLoC/Cubit]
    B --> C[Repository]
    C --> D[API Service]
    D --> E[Backend API]
    E --> D
    D --> C
    C --> F[Local Cache]
    C --> B
    B --> A
```

### 1. Presentation Layer
- Widgets consume state from BLoC/Cubit
- User interactions trigger events/methods
- UI automatically rebuilds on state changes

### 2. Business Logic Layer
- BLoCs/Cubits handle business logic
- Emit new states based on events
- Coordinate between repositories

### 3. Data Layer
- Repositories abstract data sources
- Handle network requests and caching
- Provide clean data to business logic

## State Management

### BLoC Pattern Implementation
```dart
// Example Cubit
class GetProductsCubit extends Cubit<GetProductsState> {
  final ProductsRepo _repo;
  
  GetProductsCubit(this._repo) : super(GetProductsInitial());
  
  Future<void> getProducts() async {
    emit(GetProductsLoading());
    final result = await _repo.getProducts();
    result.fold(
      onSuccess: (products) => emit(GetProductsSuccess(products)),
      onFailure: (error) => emit(GetProductsFailure(error)),
    );
  }
}
```

### State Structure
- **Initial**: Default state
- **Loading**: Operation in progress
- **Success**: Operation completed successfully
- **Failure/Error**: Operation failed with error

## Navigation

### GoRouter Configuration
- Declarative route definitions
- Type-safe parameter passing
- Route guards for authentication
- Deep linking support

### Route Structure
```dart
GoRoute(
  path: '/products/:id',
  builder: (context, state) => BlocProvider(
    create: (context) => sl<GetProductDetailsCubit>(),
    child: ProductDetailsScreen(
      id: int.parse(state.pathParameters['id']!),
    ),
  ),
)
```

## Dependency Injection

### Service Registration
```dart
// Core services
sl.registerSingleton<DioClient>(DioClient());
sl.registerLazySingleton<SessionCubit>(() => SessionCubit());

// Repositories
sl.registerLazySingleton<ProductsRepo>(() => ProductsRepoImpl(sl<ProductsApi>()));

// BLoCs/Cubits
sl.registerFactory<GetProductsCubit>(() => GetProductsCubit(sl<ProductsRepo>()));
```

### Service Locator Pattern
- Global service locator (`sl`) for dependency resolution
- Singleton pattern for services
- Factory pattern for stateful components

## Configuration

### App Flavors
- **Development**: Debug builds with development API
- **Production**: Release builds with production API

### Environment Configuration
```dart
FlavorConfig(
  baseUrl: 'https://api.incart.com',
  flavor: Flavor.prod
);
```

### Firebase Configuration
- Separate configurations for dev/prod
- FCM for push notifications
- Remote config for feature flags

## Development Guidelines

### 1. Code Organization
- Group related files in feature directories
- Separate data, business logic, and presentation layers
- Use barrel exports for cleaner imports

### 2. State Management
- Use Cubits for simple state management
- Use BLoCs for complex business logic
- Keep states immutable using Equatable

### 3. Error Handling
- Centralized error handling in repositories
- User-friendly error messages
- Proper logging for debugging

### 4. Testing Strategy
- Unit tests for business logic
- Widget tests for UI components
- Integration tests for critical flows

### 5. Performance Considerations
- Use const constructors where possible
- Implement pagination for large lists
- Cache network requests appropriately
- Optimize image loading and caching

### 6. Localization
- Extract all user-facing strings
- Support multiple languages (Arabic, English)
- Use EasyLocalization for translations

### 7. Security
- Secure token storage
- API request encryption
- Input validation
- Authentication guards

## Best Practices

### 1. Widget Development
- Create reusable components in `shared/widgets/`
- Use composition over inheritance
- Implement proper dispose methods

### 2. API Integration
- Use repository pattern for data access
- Handle network errors gracefully
- Implement retry mechanisms
- Cache responses when appropriate

### 3. State Management
- Keep state classes immutable
- Use copyWith for state updates
- Implement proper state equality

### 4. Code Quality
- Follow Dart/Flutter linting rules
- Use meaningful variable and function names
- Add comprehensive documentation
- Implement proper error handling

This architecture provides a scalable, maintainable, and testable foundation for the InCart e-commerce application, following Flutter best practices and clean architecture principles.
