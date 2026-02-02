#  Project Architecture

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

 is a Flutter-based e-commerce mobile application that provides users with a comprehensive shopping experience. The app features product browsing, cart management, order processing, user authentication, and various e-commerce functionalities.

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
  baseUrl: 'https://api..com',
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

This architecture provides a scalable, maintainable, and testable foundation for the  e-commerce application, following Flutter best practices and clean architecture principles.


# Authentication Feature Documentation

The Authentication feature provides comprehensive user authentication and management capabilities for the InCart application, including phone-based OTP authentication, email registration, user profile management, and Firebase push notification integration.

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Data Layer](#data-layer)
- [Presentation Layer](#presentation-layer)
- [Usage Examples](#usage-examples)
- [Testing](#testing)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

## Architecture Overview

The Authentication feature follows Clean Architecture principles with clear separation of concerns:

```
lib/features/auth/
├── data/
│   ├── auth_apis.dart              # API service layer
│   ├── model/
│   │   ├── user_model.dart         # User data model with caching
│   │   └── register_model.dart     # Registration data model
│   └── repo/
│       ├── auth_repo.dart          # Repository interface
│       └── auth_repo_impl.dart     # Repository implementation
└── presentation/
    ├── bloc/
    │   ├── register_bloc.dart      # Registration BLoC
    │   ├── register_event.dart     # Registration events
    │   └── register_state.dart     # Registration states
    ├── cubits/
    │   ├── login/                  # Login state management
    │   └── send_otp/               # OTP state management
    ├── login_screen/               # Login UI components
    ├── otp_screen/                 # OTP verification UI
    └── sign_up/                    # Registration UI
```

### Key Features

- **Phone Authentication**: OTP-based login and registration
- **Email Registration**: Traditional email/password registration
- **User Caching**: Automatic user session persistence
- **Firebase Integration**: Push notification token management
- **Profile Management**: Update user information and avatar
- **Notifications**: Retrieve and manage user notifications

## Data Layer

### Models

#### UserModel

The `UserModel` represents authenticated users with caching capabilities:

```dart
class UserModel extends Equatable with CacheableMixin<UserModel> {
  final int id;
  final String name;
  final String? email;
  final String phone;
  final String token;
  final String? image;
  final XFile? imageFile;

  const UserModel({
    required this.id,
    required this.name,
    this.email,
    required this.phone,
    required this.token,
    this.image,
    this.imageFile,
  });
}
```

**Key Features:**
- Implements `CacheableMixin` for automatic persistence
- Provides static authentication status checks
- Supports profile image handling with `XFile`
- Form data conversion for multipart uploads

**Static Methods:**
- `UserModel.isGuestUser`: Check if user is authenticated
- `UserModel.isAuthenticated`: Check authentication status
- `UserModel.cache()`: Retrieve cached user instance

#### RegisterModel

The `RegisterModel` handles registration data for both email and phone registration:

```dart
class RegisterModel extends Equatable {
  final String? name, phone, email, password;
  final int? cityId;

  const RegisterModel({
    this.name,
    this.phone,
    this.email,
    this.password,
    this.cityId,
  });
}
```

**Key Methods:**
- `toEmailRegisterMap()`: Convert to email registration payload
- `toPhoneRegisterMap()`: Convert to phone registration payload

### Repository Layer

#### AuthRepo Interface

```dart
abstract class AuthRepo {
  Future<Result> sendOTP(String phone, {required OtpType type});
  Future<Result<String>> emailRegister(RegisterModel model);
  Future<Result<void>> phoneRegister(RegisterModel model, String otp);
  Future<Result> phoneLogin(String phone, String otp);
  Future<Result> updateAccount(UserModel model);
  Future<Result> logout();
  Future<Result> getNotifications();
  Future<Result> readNotifications(List<int> ids);
}
```

#### AuthRepoImpl

The repository implementation handles:
- API response transformation
- User caching after successful authentication
- Firebase token management
- Error handling with `Result` pattern

### API Layer

#### AuthApis

The `AuthApis` class provides low-level API communication:

```dart
class AuthApis {
  final DioClient _client;
  final String _countryKey = '+966'; // Saudi Arabia country code

  // Core authentication methods
  Future<Result> sendOTP(String phone, {required OtpType type});
  Future<Result> emailRegister(RegisterModel model);
  Future<Result> phoneRegister(RegisterModel model, String otp);
  Future<Result> phoneLogin(String phone, String otp);
  
  // User management
  Future<Result> updateAccount(UserModel model);
  Future<Result> logout();
  Future<Result> deleteAccount();
  
  // Firebase integration
  Future updateFirebaseToken();
  
  // Notifications
  Future<Result> getNotifications();
  Future<Result> readNotifications(List<int> ids);
}
```

**OTP Types:**
```dart
enum OtpType {
  register(1),  // For new user registration
  login(2),     // For existing user login
  update(3);    // For profile updates
}
```

## Presentation Layer

### State Management

#### RegisterBloc

Handles user registration with both email and phone methods:

```dart
class RegisterBloc extends Bloc<RegisterEvent, RegisterState> {
  final AuthRepo _repo;

  RegisterBloc(this._repo) : super(const RegisterState()) {
    on<RegisterWithEmailSubmitted>(_onEmailRegisterSubmitted);
    on<RegisterWithPhoneSubmitted>(_onPhoneRegisterSubmitted);
  }
}
```

**Events:**
- `RegisterWithEmailSubmitted`: Email registration
- `RegisterWithPhoneSubmitted`: Phone registration with OTP

**States:**
- `RegisterStatus.initial`: Initial state
- `RegisterStatus.loading`: Registration in progress
- `RegisterStatus.success`: Registration successful
- `RegisterStatus.failure`: Registration failed

#### LoginCubit

Manages phone-based login authentication:

```dart
class LoginCubit extends Cubit<LoginState> {
  final AuthRepo _repo;

  Future<void> phoneLogin(String phone, String otp) async {
    emit(LoginLoading());
    final result = await _repo.phoneLogin(phone, otp);
    result.fold(
      onSuccess: (data) => emit(LoginSuccess()),
      onFailure: (error) {
        if (error.statusCode == 400) {
          emit(LoginNotFound()); // User not registered
        } else {
          emit(LoginError(error));
        }
      },
    );
  }
}
```

#### SendOtpCubit

Handles OTP generation and sending:

```dart
class SendOtpCubit extends Cubit<SendOtpState> {
  final AuthRepo _repo;

  sendOTP(String phone, {required OtpType type}) async {
    emit(SendOtpLoading());
    final result = await _repo.sendOTP(phone, type: type);
    result.fold(
      onSuccess: (data) => emit(SendOtpSuccess()),
      onFailure: (error) => emit(SendOtpError(error)),
    );
  }
}
```

## Usage Examples

### 1. Phone Registration Flow

```dart
// Step 1: Send OTP for registration
final sendOtpCubit = context.read<SendOtpCubit>();
await sendOtpCubit.sendOTP(
  '501234567', // Phone number without country code
  type: OtpType.register,
);

// Step 2: Register with OTP
final registerBloc = context.read<RegisterBloc>();
final registerModel = RegisterModel(
  name: 'Ahmed Ali',
  phone: '501234567',
  cityId: 1,
);

registerBloc.add(RegisterWithPhoneSubmitted(
  model: registerModel,
  otp: '123456', // User-entered OTP
));
```

### 2. Phone Login Flow

```dart
// Step 1: Send OTP for login
final sendOtpCubit = context.read<SendOtpCubit>();
await sendOtpCubit.sendOTP(
  '501234567',
  type: OtpType.login,
);

// Step 2: Login with OTP
final loginCubit = context.read<LoginCubit>();
await loginCubit.phoneLogin('501234567', '123456');
```

### 3. Email Registration

```dart
final registerBloc = context.read<RegisterBloc>();
final registerModel = RegisterModel(
  name: 'Ahmed Ali',
  email: 'ahmed@example.com',
  password: 'securePassword123',
  cityId: 1,
);

registerBloc.add(RegisterWithEmailSubmitted(model: registerModel));
```

### 4. Check Authentication Status

```dart
// Check if user is authenticated
if (UserModel.isAuthenticated) {
  // User is logged in
  final user = UserModel.cache();
  print('Welcome ${user?.name}');
} else {
  // Redirect to login
  LoginScreen.push(context);
}
```

### 5. Update User Profile

```dart
final authRepo = sl<AuthRepo>();
final currentUser = UserModel.cache()!;

// Update user with new image
final updatedUser = currentUser.copyWith(
  name: 'New Name',
  imageFile: selectedImageFile, // XFile from image picker
);

final result = await authRepo.updateAccount(updatedUser);
result.fold(
  onSuccess: (data) {
    // Profile updated successfully
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(content: Text('Profile updated successfully')),
    );
  },
  onFailure: (error) {
    // Handle error
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(content: Text('Error: ${error.message}')),
    );
  },
);
```

### 6. Logout

```dart
final authRepo = sl<AuthRepo>();

final result = await authRepo.logout();
result.fold(
  onSuccess: (data) {
    // Clear cached user data
    UserModel.cache()?.clearFromCache();
    
    // Navigate to login
    LoginScreen.go(context);
  },
  onFailure: (error) {
    print('Logout error: ${error.message}');
  },
);
```

### 7. Manage Notifications

```dart
final authRepo = sl<AuthRepo>();

// Get notifications
final notificationsResult = await authRepo.getNotifications();
notificationsResult.fold(
  onSuccess: (notifications) {
    // Display notifications
    print('Received ${notifications.length} notifications');
  },
  onFailure: (error) {
    print('Error loading notifications: ${error.message}');
  },
);

// Mark notifications as read
await authRepo.readNotifications([1, 2, 3]); // Notification IDs
```

### 8. Widget Integration Example

```dart
class LoginScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MultiBlocProvider(
      providers: [
        BlocProvider(create: (context) => sl<SendOtpCubit>()),
        BlocProvider(create: (context) => sl<LoginCubit>()),
      ],
      child: BlocListener<LoginCubit, LoginState>(
        listener: (context, state) {
          if (state is LoginSuccess) {
            // Navigate to home
            context.go('/home');
          } else if (state is LoginNotFound) {
            // Show registration option
            showDialog(
              context: context,
              builder: (context) => AlertDialog(
                title: Text('User Not Found'),
                content: Text('Would you like to register?'),
                actions: [
                  TextButton(
                    onPressed: () => RegisterScreen.push(context),
                    child: Text('Register'),
                  ),
                ],
              ),
            );
          } else if (state is LoginError) {
            // Show error
            ScaffoldMessenger.of(context).showSnackBar(
              SnackBar(content: Text(state.error.message)),
            );
          }
        },
        child: LoginFormWidget(),
      ),
    );
  }
}
```

## Testing

### Unit Tests

#### Testing AuthRepo

```dart
group('AuthRepoImpl', () {
  late AuthRepoImpl authRepo;
  late MockAuthApis mockAuthApis;

  setUp(() {
    mockAuthApis = MockAuthApis();
    authRepo = AuthRepoImpl(mockAuthApis);
  });

  test('should send OTP successfully', () async {
    // Arrange
    when(() => mockAuthApis.sendOTP(any(), type: any(named: 'type')))
        .thenAnswer((_) async => Result.success('success'));

    // Act
    final result = await authRepo.sendOTP('501234567', type: OtpType.login);

    // Assert
    expect(result.isSuccess, true);
    verify(() => mockAuthApis.sendOTP('501234567', type: OtpType.login));
  });

  test('should handle phone login successfully', () async {
    // Arrange
    final mockResponse = {
      'data': {
        'id': 1,
        'name': 'Test User',
        'phone': '501234567',
        'token': 'test_token',
      }
    };
    
    when(() => mockAuthApis.phoneLogin(any(), any()))
        .thenAnswer((_) async => Result.success(mockResponse));

    // Act
    final result = await authRepo.phoneLogin('501234567', '123456');

    // Assert
    expect(result.isSuccess, true);
    verify(() => mockAuthApis.phoneLogin('501234567', '123456'));
  });
});
```

#### Testing UserModel

```dart
group('UserModel', () {
  test('should create user from JSON', () {
    // Arrange
    final json = {
      'id': 1,
      'name': 'Test User',
      'email': 'test@example.com',
      'phone': '501234567',
      'token': 'test_token',
      'image': 'profile.jpg',
    };

    // Act
    final user = UserModel.fromJson(json);

    // Assert
    expect(user.id, 1);
    expect(user.name, 'Test User');
    expect(user.email, 'test@example.com');
    expect(user.phone, '501234567');
    expect(user.token, 'test_token');
    expect(user.image, 'profile.jpg');
  });

  test('should convert to FormData correctly', () async {
    // Arrange
    final user = UserModel(
      id: 1,
      name: 'Test User',
      phone: '501234567',
      token: 'test_token',
    );

    // Act
    final formData = await user.toFormData();

    // Assert
    expect(formData.fields.any((field) => field.key == 'name'), true);
    expect(formData.fields.any((field) => field.key == 'phone'), true);
    expect(formData.fields.any((field) => field.key == '_method'), true);
  });
});
```

### BLoC Tests

#### Testing RegisterBloc

```dart
group('RegisterBloc', () {
  late RegisterBloc registerBloc;
  late MockAuthRepo mockAuthRepo;

  setUp(() {
    mockAuthRepo = MockAuthRepo();
    registerBloc = RegisterBloc(mockAuthRepo);
  });

  blocTest<RegisterBloc, RegisterState>(
    'emits [loading, success] when email registration succeeds',
    build: () {
      when(() => mockAuthRepo.emailRegister(any()))
          .thenAnswer((_) async => Result.success('success'));
      return registerBloc;
    },
    act: (bloc) => bloc.add(RegisterWithEmailSubmitted(
      model: RegisterModel(
        name: 'Test User',
        email: 'test@example.com',
        password: 'password',
        cityId: 1,
      ),
    )),
    expect: () => [
      RegisterState(status: RegisterStatus.loading),
      RegisterState(status: RegisterStatus.success),
    ],
  );

  blocTest<RegisterBloc, RegisterState>(
    'emits [loading, failure] when phone registration fails',
    build: () {
      when(() => mockAuthRepo.phoneRegister(any(), any()))
          .thenAnswer((_) async => Result.failure(
                ApiException(message: 'Invalid OTP', statusCode: 400),
              ));
      return registerBloc;
    },
    act: (bloc) => bloc.add(RegisterWithPhoneSubmitted(
      model: RegisterModel(name: 'Test User', phone: '501234567', cityId: 1),
      otp: '123456',
    )),
    expect: () => [
      RegisterState(status: RegisterStatus.loading),
      RegisterState(
        status: RegisterStatus.failure,
        errorMessage: 'Invalid OTP',
      ),
    ],
  );
});
```

#### Testing LoginCubit

```dart
group('LoginCubit', () {
  late LoginCubit loginCubit;
  late MockAuthRepo mockAuthRepo;

  setUp(() {
    mockAuthRepo = MockAuthRepo();
    loginCubit = LoginCubit(mockAuthRepo);
  });

  blocTest<LoginCubit, LoginState>(
    'emits [loading, success] when login succeeds',
    build: () {
      when(() => mockAuthRepo.phoneLogin(any(), any()))
          .thenAnswer((_) async => Result.success('success'));
      return loginCubit;
    },
    act: (cubit) => cubit.phoneLogin('501234567', '123456'),
    expect: () => [LoginLoading(), LoginSuccess()],
  );

  blocTest<LoginCubit, LoginState>(
    'emits [loading, notFound] when user not registered',
    build: () {
      when(() => mockAuthRepo.phoneLogin(any(), any()))
          .thenAnswer((_) async => Result.failure(
                ApiException(message: 'User not found', statusCode: 400),
              ));
      return loginCubit;
    },
    act: (cubit) => cubit.phoneLogin('501234567', '123456'),
    expect: () => [LoginLoading(), LoginNotFound()],
  );
});
```

### Widget Tests

```dart
group('LoginScreen Widget Tests', () {
  testWidgets('should display login form', (tester) async {
    await tester.pumpWidget(
      MaterialApp(
        home: MultiBlocProvider(
          providers: [
            BlocProvider<SendOtpCubit>(
              create: (context) => MockSendOtpCubit(),
            ),
            BlocProvider<LoginCubit>(
              create: (context) => MockLoginCubit(),
            ),
          ],
          child: LoginScreen(),
        ),
      ),
    );

    // Verify UI elements
    expect(find.text('login'), findsOneWidget);
    expect(find.byType(PhoneLoginWidget), findsOneWidget);
    expect(find.text('create_account'), findsOneWidget);
  });

  testWidgets('should navigate to register on button tap', (tester) async {
    // Test navigation to register screen
    await tester.pumpWidget(TestApp(child: LoginScreen()));
    
    await tester.tap(find.text('create_account'));
    await tester.pumpAndSettle();
    
    // Verify navigation occurred
    expect(find.byType(RegisterScreen), findsOneWidget);
  });
});
```

## Best Practices

### 1. Security Considerations

```dart
// Always validate phone numbers before sending OTP
bool isValidSaudiPhone(String phone) {
  final phoneRegex = RegExp(r'^5[0-9]{8}$');
  return phoneRegex.hasMatch(phone);
}

// Implement rate limiting for OTP requests
class OtpRateLimiter {
  static const Duration cooldownPeriod = Duration(minutes: 1);
  static DateTime? _lastOtpRequest;
  
  static bool canRequestOtp() {
    if (_lastOtpRequest == null) return true;
    return DateTime.now().difference(_lastOtpRequest!) > cooldownPeriod;
  }
  
  static void recordOtpRequest() {
    _lastOtpRequest = DateTime.now();
  }
}
```

### 2. Error Handling

```dart
// Handle different types of authentication errors
void handleAuthError(ApiException error) {
  switch (error.statusCode) {
    case 400:
      showErrorDialog('Invalid credentials or OTP');
      break;
    case 401:
      showErrorDialog('Session expired. Please login again.');
      clearUserSession();
      break;
    case 429:
      showErrorDialog('Too many requests. Please try again later.');
      break;
    case 500:
      showErrorDialog('Server error. Please try again.');
      break;
    default:
      showErrorDialog('An unexpected error occurred.');
  }
}
```

### 3. User Experience

```dart
// Show loading states for better UX
Widget buildAuthButton() {
  return BlocBuilder<LoginCubit, LoginState>(
    builder: (context, state) {
      if (state is LoginLoading) {
        return ElevatedButton(
          onPressed: null,
          child: Row(
            mainAxisSize: MainAxisSize.min,
            children: [
              SizedBox(
                width: 20,
                height: 20,
                child: CircularProgressIndicator(strokeWidth: 2),
              ),
              SizedBox(width: 8),
              Text('Logging in...'),
            ],
          ),
        );
      }
      
      return ElevatedButton(
        onPressed: () => _handleLogin(),
        child: Text('Login'),
      );
    },
  );
}
```

### 4. Dependency Injection Setup

```dart
// Register auth dependencies
void registerAuthDependencies() {
  // APIs
  sl.registerLazySingleton<AuthApis>(() => AuthApis(sl<DioClient>()));
  
  // Repositories
  sl.registerLazySingleton<AuthRepo>(() => AuthRepoImpl(sl<AuthApis>()));
  
  // BLoCs and Cubits
  sl.registerFactory(() => RegisterBloc(sl<AuthRepo>()));
  sl.registerFactory(() => LoginCubit(sl<AuthRepo>()));
  sl.registerFactory(() => SendOtpCubit(sl<AuthRepo>()));
}
```

### 5. Background Task Handling

```dart
// Handle Firebase token updates
class AuthService {
  static Future<void> refreshFirebaseToken() async {
    if (UserModel.isAuthenticated) {
      final authApis = sl<AuthApis>();
      await authApis.updateFirebaseToken();
    }
  }
  
  static Future<void> handleTokenRefresh() async {
    FirebaseMessaging.instance.onTokenRefresh.listen((token) {
      refreshFirebaseToken();
    });
  }
}
```

## Troubleshooting

### Common Issues

#### 1. OTP Not Received

**Problem**: Users not receiving OTP messages
**Solutions**:
- Verify phone number format (Saudi numbers: 5XXXXXXXX)
- Check if SMS service is configured correctly
- Implement retry mechanism with exponential backoff

```dart
Future<void> resendOtpWithRetry(String phone, OtpType type) async {
  int attempts = 0;
  const maxAttempts = 3;
  
  while (attempts < maxAttempts) {
    try {
      final result = await authRepo.sendOTP(phone, type: type);
      if (result.isSuccess) return;
      
      attempts++;
      if (attempts < maxAttempts) {
        await Future.delayed(Duration(seconds: 2 * attempts));
      }
    } catch (e) {
      attempts++;
      if (attempts >= maxAttempts) rethrow;
    }
  }
  
  throw Exception('Failed to send OTP after $maxAttempts attempts');
}
```

#### 2. Session Expiry

**Problem**: User sessions expire unexpectedly
**Solutions**:
- Implement token refresh mechanism
- Handle 401 errors globally
- Clear cache on session expiry

```dart
class SessionManager {
  static Future<void> handleSessionExpiry() async {
    // Clear cached user data
    final user = UserModel.cache();
    user?.clearFromCache();
    
    // Clear navigation stack and go to login
    final context = navigatorKey.currentContext!;
    context.go('/login');
    
    // Show session expired message
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(content: Text('Session expired. Please login again.')),
    );
  }
}
```

#### 3. Network Connectivity Issues

**Problem**: Authentication fails due to network issues
**Solutions**:
- Implement retry logic
- Cache authentication status
- Show appropriate error messages

```dart
Future<Result> authenticateWithRetry(String phone, String otp) async {
  int retryCount = 0;
  const maxRetries = 3;
  
  while (retryCount < maxRetries) {
    try {
      return await authRepo.phoneLogin(phone, otp);
    } on DioException catch (e) {
      if (e.type == DioExceptionType.connectionTimeout ||
          e.type == DioExceptionType.receiveTimeout) {
        retryCount++;
        if (retryCount < maxRetries) {
          await Future.delayed(Duration(seconds: 2 * retryCount));
          continue;
        }
      }
      rethrow;
    }
  }
  
  throw Exception('Authentication failed after $maxRetries attempts');
}
```

#### 4. Image Upload Issues

**Problem**: Profile image upload fails
**Solutions**:
- Validate image size and format
- Compress images before upload
- Handle upload progress

```dart
Future<Result> updateProfileWithImage(UserModel user) async {
  // Validate image file
  if (user.imageFile != null) {
    final file = File(user.imageFile!.path);
    final fileSize = await file.length();
    
    // Check file size (5MB limit)
    if (fileSize > 5 * 1024 * 1024) {
      return Result.failure(
        ApiException(
          message: 'Image size must be less than 5MB',
          statusCode: 400,
        ),
      );
    }
    
    // Check file format
    final extension = user.imageFile!.path.split('.').last.toLowerCase();
    if (!['jpg', 'jpeg', 'png'].contains(extension)) {
      return Result.failure(
        ApiException(
          message: 'Only JPG and PNG images are allowed',
          statusCode: 400,
        ),
      );
    }
  }
  
  return await authRepo.updateAccount(user);
}
```

