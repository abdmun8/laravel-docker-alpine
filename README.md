# Laravel Docker Setup

This Docker setup provides a complete development environment for Laravel applications with PHP-FPM, Nginx, and Supervisor.

## File Structure

Place these files in your Laravel project's root directory:

```
your-laravel-project/
├── Dockerfile
├── docker-compose.yml
├── docker/
│   ├── nginx.conf
│   └── supervisord.conf
└── README.md
```

## Prerequisites

- Docker and Docker Compose installed on your system
- An existing Laravel project

## Setup Instructions

### 1. Copy Docker Files to Your Laravel Project

Copy all the Docker files to your Laravel project's root directory:

```bash
# Copy Docker configuration files to your Laravel project
cp Dockerfile docker-compose.yml /path/to/your-laravel-project/
cp -r docker/ /path/to/your-laravel-project/
```

### 2. Navigate to Your Laravel Project

```bash
cd /path/to/your-laravel-project
```

### 3. Build and Run the Docker Container

```bash
# Build the Docker image and start the container
docker-compose up --build
```

Or to run in the background:

```bash
docker-compose up --build -d
```

### 4. Access Your Application

Your Laravel application will be available at: `http://localhost:8000`

## Configuration

### Environment Variables

The application uses these environment variables (defined in docker-compose.yml):

```yaml
environment:
  - APP_ENV=local
  - APP_KEY=base64:rNOhFqTq5Zwh9JruB1QKdlrKBtHXJVLH6blVBfZdbSw=
```

Make sure to:
1. Update the `APP_KEY` with your application's key
2. Add any other environment variables your application needs

### Database Configuration

The Dockerfile creates a SQLite database at `database/database.sqlite`. 

Update your `.env` file to use SQLite:

```env
DB_CONNECTION=sqlite
DB_DATABASE=/var/www/database/database.sqlite
```

## Development Workflow

### Making Changes to Your Code

Since your code is copied into the container during build, you need to rebuild the container after making code changes:

```bash
docker-compose up --build
```

### Running Artisan Commands

To run Laravel artisan commands inside the container:

```bash
docker-compose exec app php artisan <command>
```

Example:
```bash
docker-compose exec app php artisan migrate
docker-compose exec app php artisan tinker
```

### Accessing the Container Shell

To access the container's shell:

```bash
docker-compose exec app bash
```

## Services Included

- **PHP 8.4-FPM**: PHP runtime with OPcache
- **Nginx**: Web server
- **Supervisor**: Process manager to keep services running
- **SQLite**: Database (configured for Laravel)
- **Node.js & NPM**: For building frontend assets

## Troubleshooting

### Permission Issues

If you encounter permission issues with storage or bootstrap/cache directories, run:

```bash
docker-compose exec app chown -R www-data:www-data storage bootstrap/cache database
```

### Database Issues

If the SQLite database doesn't exist or has permission issues:

```bash
docker-compose exec app touch database/database.sqlite
docker-compose exec app chown www-data:www-data database/database.sqlite
```

### Viewing Logs

To view application logs:

```bash
docker-compose logs app
```

To view Nginx logs:

```bash
docker-compose logs app | grep nginx
```

### Stopping the Container

To stop and remove the container:

```bash
docker-compose down
```

## Customization

### Changing the Port

To change the exposed port from 8000 to another port, modify the `ports` section in `docker-compose.yml`:

```yaml
ports:
  - "8080:80"  # Changes external port to 8080
```

### Adding More Environment Variables

Add additional environment variables in the `docker-compose.yml` file:

```yaml
environment:
  - APP_ENV=local
  - APP_KEY=your-app-key
  - DB_CONNECTION=sqlite
  - CACHE_DRIVER=redis
  # Add more variables as needed
```

## Production Considerations

This Docker setup is optimized for development. For production deployment, consider:

1. Using multi-stage builds to reduce image size
2. Implementing proper volume mounts for persistent data
3. Adding health checks
4. Implementing proper secrets management
5. Using a production-ready web server configuration

## Support

For issues related to:
- Docker: Refer to Docker documentation
- Laravel: Refer to Laravel documentation
- This setup: Check the troubleshooting section above