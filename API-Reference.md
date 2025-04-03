This page provides a comprehensive reference of the APIs available in nest-config-loader.

## ConfigModule

The `ConfigModule` is the main entry point for integrating the configuration system with your NestJS application.

### Methods

#### `forRoot()`

Registers the `ConfigModule` in your NestJS application.

```typescript
static forRoot(): DynamicModule
```

**Usage:**

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from 'nest-config-loader';

@Module({
  imports: [
    ConfigModule.forRoot(),
  ],
})
export class AppModule {}
```

## ConfigService

The `ConfigService` provides access to configuration values within the NestJS dependency injection system.

### Methods

#### `get<T>(key: string, defaultValue?: T): T`

Retrieves a configuration value by key with optional default value.

**Parameters:**
- `key`: A string representing the path to the configuration value using dot notation
- `defaultValue` (optional): A value to return if the configuration key is not found

**Returns:**
- The configuration value if found, or the default value if provided

**Usage:**

```typescript
const port = this.configService.get<number>('app.port', 3000);
const apiKey = this.configService.get<string>('api.key'); // undefined if not found
```

## Global Functions

### `getConfig<T>(key: string, defaultValue?: T): T | undefined`

A utility function that provides direct access to configuration values without requiring dependency injection.

**Parameters:**
- `key`: A string representing the path to the configuration value using dot notation
- `defaultValue` (optional): A value to return if the configuration key is not found

**Returns:**
- The configuration value if found
- The default value if provided and the key is not found
- `undefined` if the key is not found and no default value is provided

**Usage:**

```typescript
import { getConfig } from 'nest-config-loader';

const apiUrl = getConfig<string>('api.url', 'https://api.example.com');
```

### `loadConfig(): Promise<Config>`

Loads configuration files from the specified directories according to the current environment.

**Returns:**
- A Promise that resolves to the merged configuration object

**Usage:**

```typescript
import { loadConfig } from 'nest-config-loader';

async function bootstrap() {
  const config = await loadConfig();
  console.log('Configuration loaded:', config);
  
  // Start your application...
}
```

## Types

### `Config`

Represents the structure of configuration objects.

```typescript
interface Config {
  [key: string]: unknown;
}
```

## Constants

### `GlobalConfig`

A constant object that holds the loaded configuration values. This is populated after `loadConfig()` is called.

**Usage:**

```typescript
import { GlobalConfig } from 'nest-config-loader';

// After configuration has been loaded
console.log(GlobalConfig);
```

## Environment Variables

nest-config-loader recognizes the following environment variables:

- `NODE_ENV`: Determines which environment-specific configuration files to load
- `NODE_CONFIG_DIR`: Specifies the directory or directories to look for configuration files (separated by `:` on UNIX or `;` on Windows)