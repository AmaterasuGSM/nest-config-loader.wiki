This page explains how nest-config-loader handles configuration files, including supported formats, load ordering, and directory configuration.

## Supported File Formats

nest-config-loader supports the following file formats:

| Format       | File Extension      | Description                              |
|--------------|---------------------|------------------------------------------|
| TypeScript   | `.ts`               | TypeScript configuration files with ESM support |
| YAML         | `.yaml`, `.yml`     | YAML configuration files                 |
| Properties   | `.properties`       | Java-style properties files              |

## File Structure

For TypeScript configuration files, the module expects either:

A default export of an object:

```typescript
// config/default.ts
export default {
  app: {
    port: 3000
  }
};
```

Or named exports that will be merged into the configuration:

```typescript
// config/default.ts
export const app = {
  port: 3000
};

export const database = {
  host: 'localhost'
};
```

For YAML files, use standard YAML structure:

```yaml
# config/default.yml
app:
  port: 3000
database:
  host: localhost
```

For Properties files, use the dotted notation:

```properties
# config/default.properties
app.port=3000
database.host=localhost
```

## Configuration Directory

By default, nest-config-loader looks for configuration files in a `config` directory at the root of your project.

You can customize this location using the `NODE_CONFIG_DIR` environment variable:

```bash
# Single directory
NODE_CONFIG_DIR=./src/config

# Multiple directories (Unix/Linux/macOS)
NODE_CONFIG_DIR=./config:./src/config

# Multiple directories (Windows)
NODE_CONFIG_DIR=./config;./src/config
```

## File Loading Order

Configuration files are loaded and merged in a specific order, with later files overriding values from earlier files. This follows a similar pattern to the `node-config` library:

1. `default.[ext]` - Base configuration with default values
2. `[environment].[ext]` - Environment-specific configuration (based on `NODE_ENV`)
3. `local.[ext]` - Local overrides (usually git-ignored)
4. `local-[environment].[ext]` - Environment-specific local overrides

Where `[ext]` can be any of the supported file extensions (`.ts`, `.yaml`, `.yml`, `.properties`).

## Environment Detection

The current environment is determined by the `NODE_ENV` environment variable. If not set, an empty string is used.

Common values for `NODE_ENV` include:
- `development` (default for many frameworks)
- `production`
- `test`
- `staging`

## Example Directory Structure

A typical configuration directory might look like this:

```
/config
  default.ts         # Default configuration for all environments
  development.ts     # Development-specific overrides
  production.ts      # Production-specific overrides
  test.ts            # Test-specific overrides
  local.ts           # Local overrides (git-ignored)
  local-development.ts  # Local development overrides (git-ignored)
```

## Multiple File Formats

You can mix and match file formats within the same directory:

```
/config
  default.yml        # Base configuration in YAML
  development.ts     # Development overrides in TypeScript
  production.properties  # Production overrides in Properties format
```

Files with the same base name but different extensions are loaded in the following order:
1. `.properties`
2. `.yaml` / `.yml`
3. `.ts`

## Merging Logic

When merging configuration from multiple files, nest-config-loader uses a deep merge strategy:
- Objects are merged recursively
- Arrays are replaced entirely (not merged)
- Primitive values (strings, numbers, booleans) replace previous values

**Example:**

```typescript
// default.ts
export default {
  database: {
    host: 'localhost',
    options: {
      pool: {
        max: 10,
        min: 2
      }
    },
    replicas: ['replica1', 'replica2']
  }
};

// production.ts
export default {
  database: {
    host: 'production-db',
    options: {
      pool: {
        max: 20
      }
    },
    replicas: ['prod-replica1', 'prod-replica2']
  }
};

// Result in production environment:
{
  database: {
    host: 'production-db',  // Replaced
    options: {
      pool: {
        max: 20,  // Replaced
        min: 2    // Kept from default
      }
    },
    replicas: ['prod-replica1', 'prod-replica2']  // Replaced entirely
  }
}
```

## Git Ignore Recommendations

It's recommended to add `local.ts`, `local.yml`, `local.properties`, and any environment-specific local files (like `local-development.ts`) to your `.gitignore` file. These files are intended for developer-specific overrides and may contain sensitive information like API keys or database credentials.

**Example .gitignore entry:**

```
# Local configuration overrides
config/local*
```