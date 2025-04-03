# Usage

This guide explains how to use nest-config-loader in your NestJS application after installation.

## Accessing Configuration

There are two ways to access your configuration:

1. Using dependency injection with `ConfigService` (recommended for NestJS services, controllers, etc.)
2. Directly using the `getConfig` function (useful for files outside the NestJS DI system)

## Method 1: Using ConfigService with Dependency Injection

Import and inject the `ConfigService` in your NestJS components:

```typescript
import { Injectable } from '@nestjs/common';
import { ConfigService } from 'nest-config-loader';

@Injectable()
export class AppService {
  constructor(private configService: ConfigService) {}

  getAppInfo(): string {
    const appName = this.configService.get<string>('app.name');
    const port = this.configService.get<number>('app.port', 3000);
    
    return `${appName} running on port ${port}`;
  }
}
```

### Available ConfigService Methods

The `ConfigService` provides the following methods:

- `get<T>(key: string, defaultValue?: T): T` - Get a configuration value by key with an optional default value
- `getOptional<T>(key: string): T | undefined` - Get a configuration value by key or `undefined` if not found

## Method 2: Direct Access with getConfig

For files outside the NestJS dependency injection system, you can use the `getConfig` function directly:

```typescript
import { getConfig } from 'nest-config-loader';

// In a standalone utility file
export function getDatabaseUri(): string {
  const host = getConfig<string>('database.host', 'localhost');
  const port = getConfig<number>('database.port', 5432);
  const database = getConfig<string>('database.database', 'my_database');
  
  return `postgresql://${host}:${port}/${database}`;
}
```

## Dot Notation for Nested Properties

Both `ConfigService.get()` and `getConfig()` support dot notation to access nested properties. Given the following configuration:

```typescript
// config/default.ts
export default {
  database: {
    postgres: {
      primary: {
        host: 'localhost',
        port: 5432
      }
    }
  }
};
```

You can access the nested host value with:

```typescript
const host = configService.get('database.postgres.primary.host');
// or
const host = getConfig('database.postgres.primary.host');
```

## Type Safety

The `get()` and `getConfig()` methods are generic, allowing you to specify the expected type of the configuration value:

```typescript
interface DatabaseConfig {
  host: string;
  port: number;
  username: string;
  password: string;
}

// Get typed configuration
const dbConfig = configService.get<DatabaseConfig>('database');

// TypeScript will provide auto-completion and type checking
console.log(dbConfig.port); // TypeScript knows this is a number
```

## Default Values

You can provide default values for configuration properties that might not be present:

```typescript
const port = configService.get<number>('app.port', 3000);
// or
const port = getConfig<number>('app.port', 3000);
```

## Handling Missing Configuration

When a configuration key is not found:

- `ConfigService.get()` without a default value will throw an error
- `ConfigService.getOptional()` will return `undefined`
- `getConfig()` will return `undefined`

```typescript
// Will throw if 'api.key' doesn't exist
const apiKey = configService.get<string>('api.key');

// Will return undefined if 'api.key' doesn't exist
const apiKey = configService.getOptional<string>('api.key');

// Will return undefined if 'api.key' doesn't exist
const apiKey = getConfig<string>('api.key');
```

## Next Steps

- See [Configuration Files](https://github.com/AmaterasuGSM/nest-config-loader/wiki/Configuration-Files) for details on file formats and loading priority
- Check out [Examples](https://github.com/AmaterasuGSM/nest-config-loader/wiki/Examples) for complete usage examples
- Learn about [Advanced Usage](https://github.com/AmaterasuGSM/nest-config-loader/wiki/Advanced-Usage) for more complex scenarios