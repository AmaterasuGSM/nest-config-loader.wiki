# Installation

This guide will walk you through the process of installing and setting up nest-config-loader in your NestJS application.

## Prerequisites

Before installing nest-config-loader, ensure you have:

- Node.js (version 16 or higher)
- A NestJS project (version 9 or higher)

## Basic Installation

Install the package using npm:

```bash
npm install nest-config-loader
```

Or if you prefer using Yarn:

```bash
yarn add nest-config-loader
```

## Project Setup

### 1. Create a configuration directory

By default, nest-config-loader looks for configuration files in a `config` directory at the root of your project. Create this directory if it doesn't already exist:

```bash
mkdir config
```

### 2. Create your first configuration file

Create a default configuration file in the format of your choice. Here are examples for each supported format:

**TypeScript (config/default.ts):**

```typescript
export default {
  app: {
    name: 'my-nestjs-app',
    port: 3000,
    environment: 'development'
  },
  database: {
    host: 'localhost',
    port: 5432,
    username: 'postgres',
    password: 'password',
    database: 'my_database'
  }
};
```

**YAML (config/default.yml):**

```yaml
app:
  name: my-nestjs-app
  port: 3000
  environment: development
database:
  host: localhost
  port: 5432
  username: postgres
  password: password
  database: my_database
```

**Properties (config/default.properties):**

```properties
app.name=my-nestjs-app
app.port=3000
app.environment=development
database.host=localhost
database.port=5432
database.username=postgres
database.password=password
database.database=my_database
```

### 3. Import the ConfigModule in your application

In your `app.module.ts` file, import and register the `ConfigModule`:

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from 'nest-config-loader';
import { AppController } from './app.controller';
import { AppService } from './app.service';

@Module({
  imports: [
    ConfigModule.forRoot(),
    // Other modules...
  ],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
```

## Installation Options

### Custom Configuration Directory

If you want to store your configuration files in a different directory, set the `NODE_CONFIG_DIR` environment variable:

```env
# In your .env file
NODE_CONFIG_DIR=./src/config

# Or when starting your application
NODE_CONFIG_DIR=./src/config npm run start
```

You can specify multiple directories by separating them with a colon (`:`) on Unix-like systems or a semicolon (`;`) on Windows.

### Environment-Specific Configuration

To use environment-specific configuration, set the `NODE_ENV` environment variable:

```env
# In your .env file
NODE_ENV=production

# Or when starting your application
NODE_ENV=production npm run start
```

Then create corresponding configuration files like `production.ts`, `production.yml`, or `production.properties`.

## Next Steps

After installation, check out the [Usage](https://github.com/AmaterasuGSM/nest-config-loader/wiki/Usage) guide to learn how to access your configuration values within your application.