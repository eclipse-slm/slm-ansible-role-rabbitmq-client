# RabbitMQ Client Role

This Ansible role manages RabbitMQ resources (exchanges and users) via the RabbitMQ Management API.

## Requirements

- Ansible 2.2 or higher
- `community.rabbitmq` collection installed
- Access to a running RabbitMQ instance with Management API enabled

## Role Variables

### Required Variables

| Variable | Description |
|----------|-------------|
| `ENV.RABBITMQ.SCHEME.INTERNAL` | Scheme of the RabbitMQ Management API (e.g., "http" or "https") |
| `ENV.RABBITMQ.HOST.INTERNAL` | Host of the RabbitMQ Management API |
| `ENV.RABBITMQ.MANAGEMENT_PORT.INTERNAL` | Port of the RabbitMQ Management API (default: 15672) |
| `app_configs.rabbitmq.users.admin.username` | Username for RabbitMQ Management API admin user |
| `app_configs.rabbitmq.users.admin.password` | Password for RabbitMQ Management API admin user |

### Optional Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `_tags` | Tags to be added to the user | `''` |
| `_permissions` | Permissions to be added to the user | `[]` |
| `add_user_to_app_config` | Whether to add the user to the app config | `true` |

## Dependencies

This role has no external dependencies.

## Example Playbook

### Adding a RabbitMQ Exchange

```yaml
- hosts: servers
  roles:
    - role: eclipse-slm.rabbitmq_client
      tasks_from: add_exchange
      _exchange_name: "my_exchange"
```

### Adding a RabbitMQ User

```yaml
- hosts: servers
  roles:
    - role: eclipse-slm.rabbitmq_client
      tasks_from: add_user
      _username: "my_user"
      app_configs:
        rabbitmq:
          users:
            my_user:
              username: "my_user"
              password: "my_password"
```

### Complete Example with Variables

```yaml
- hosts: servers
  vars:
    ENV:
      RABBITMQ:
        SCHEME:
          INTERNAL: "http"
        HOST:
          INTERNAL: "localhost"
        MANAGEMENT_PORT:
          INTERNAL: "15672"
    app_configs:
      rabbitmq:
        users:
          admin:
            username: "rabbitmq"
            password: "rabbitmq"
          test_user:
            username: "test_user"
            password: "test_password"
  roles:
    - role: eclipse-slm.rabbitmq_client
      add_user_to_app_config: false
    - role: eclipse-slm.rabbitmq_client
      tasks_from: add_exchange
      _exchange_name: "test_exchange"
```

## License

MIT-0

## Author Information

**Author**: Benjamin Goetz  
**Company**: Fraunhofer IPA  
**Namespace**: eclipse-slm

## Secrets in the output

Tasks that handle passwords, tokens, client secrets or configs read from Consul run with `no_log`, because the
installer log is shown in the installer UI. For debugging, run with `-e slm_log_secrets=true` to see their output;
never share such a log.
