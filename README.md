# Rails Mailer App

A simple Ruby on Rails application that demonstrates user registration with automated welcome email functionality. This project showcases the implementation of Action Mailer in a Rails 8.0 application with modern features like Solid Queue for background jobs and Docker deployment capabilities.

## 🚀 Features

- **User Registration**: Simple form-based user registration
- **Welcome Emails**: Automated welcome email sending upon user registration
- **Modern Rails Stack**: Built with Rails 8.0 and modern gems
- **Email Templates**: Both HTML and text email templates
- **Background Processing**: Solid Queue for handling email delivery
- **Docker Ready**: Includes Dockerfile and Kamal deployment configuration
- **Security**: Brakeman static analysis and RuboCop linting

## 📋 Prerequisites

- Ruby 3.x
- Rails 8.0.3+
- SQLite3
- Node.js (for asset compilation)
- SMTP server access (Gmail configured by default)

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd mailer_app
   ```

2. **Install dependencies**
   ```bash
   bundle install
   ```

3. **Set up environment variables**
   Create a `.env` file in the root directory:
   ```env
   SMTP_USERNAME=your_gmail_username
   SMTP_PASSWORD=your_gmail_app_password
   ```

4. **Set up the database**
   ```bash
   rails db:create
   rails db:migrate
   rails db:seed
   ```

5. **Start the server**
   ```bash
   rails server
   ```

6. **Visit the application**
   Open your browser and navigate to `http://localhost:3000`

## 📧 Email Configuration

The application is pre-configured to use Gmail SMTP. To set up email delivery:

1. **Enable 2-Factor Authentication** on your Gmail account
2. **Generate an App Password** for the application
3. **Set environment variables** as shown in the installation section

### Alternative SMTP Providers

You can easily switch to other SMTP providers by modifying the configuration in `config/environments/development.rb`:

```ruby
config.action_mailer.smtp_settings = {
  address: 'your-smtp-server.com',
  port: 587,
  user_name: ENV["SMTP_USERNAME"],
  password: ENV["SMTP_PASSWORD"],
  authentication: 'plain',
  enable_starttls: true
}
```

## 🏗️ Application Structure

### Models
- **User**: Simple user model with name and email attributes

### Controllers
- **UsersController**: Handles user registration and triggers welcome emails
- **ApplicationController**: Base controller with common functionality

### Mailers
- **UserMailer**: Handles welcome email sending with HTML and text templates

### Views
- **User Registration Form**: Simple form for user signup
- **Email Templates**: Welcome email templates in both HTML and text formats

## 🧪 Testing

The application includes comprehensive tests:

```bash
# Run all tests
rails test

# Run specific test files
rails test test/models/user_test.rb
rails test test/mailers/user_mailer_test.rb
rails test test/controllers/users_controller_test.rb
```

### Test Coverage
- Model validations
- Controller actions
- Mailer functionality
- Email template rendering

## 🔧 Development Tools

### Code Quality
```bash
# Run RuboCop for code style checking
bundle exec rubocop

# Run Brakeman for security analysis
bundle exec brakeman
```

### Email Preview
Access email previews in development at:
`http://localhost:3000/rails/mailers/user_mailer`

## 🌐 API Routes & Postman Testing

The application provides the following routes for testing:

### Available Routes

| Method | Endpoint | Description | Parameters |
|--------|----------|-------------|------------|
| GET    | `/` | User registration form (root) | None |
| GET    | `/users/new` | User registration form | None |
| POST   | `/users` | Create new user and send welcome email | `user[name]`, `user[email]` |

### Testing with Postman

You can test the user creation endpoint using Postman or any HTTP client:

#### Create User (POST /users)

**Request:**
```http
POST http://localhost:3000/users
Content-Type: application/x-www-form-urlencoded
```

**Body (form-data or x-www-form-urlencoded):**
```
user[name]=John Doe
user[email]=john.doe@example.com
```

**Example cURL command:**
```bash
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "user[name]=John Doe&user[email]=john.doe@example.com"
```

**Expected Response:**
- **Success**: HTTP 302 redirect to root path with success message
- **Error**: HTTP 200 with form validation errors

#### Testing JSON API (Optional Enhancement)

If you want to add JSON API support for testing, you can modify the `UsersController` to accept JSON:

```ruby
def create
  @user = User.new(user_params)
  
  respond_to do |format|
    if @user.save
      UserMailer.with(user: @user).welcome_email.deliver_now
      format.html { redirect_to root_path, notice: 'User created! Welcome email sent.' }
      format.json { render json: { message: 'User created successfully', user: @user }, status: :created }
    else
      format.html { render :new }
      format.json { render json: { errors: @user.errors }, status: :unprocessable_entity }
    end
  end
end
```

**JSON Request Example:**
```http
POST http://localhost:3000/users
Content-Type: application/json
Accept: application/json

{
  "user": {
    "name": "John Doe",
    "email": "john.doe@example.com"
  }
}
```

### Development Server
Make sure your Rails server is running before testing:
```bash
rails server
```

The application will be available at `http://localhost:3000`

## 🐳 Docker Deployment

The application includes Docker support with Kamal for easy deployment:

1. **Build the Docker image**
   ```bash
   docker build -t mailer_app .
   ```

2. **Deploy with Kamal**
   ```bash
   kamal setup
   kamal deploy
   ```

## 📁 Project Structure

```
mailer_app/
├── app/
│   ├── controllers/
│   │   ├── application_controller.rb
│   │   └── users_controller.rb
│   ├── mailers/
│   │   ├── application_mailer.rb
│   │   └── user_mailer.rb
│   ├── models/
│   │   ├── application_record.rb
│   │   └── user.rb
│   └── views/
│       ├── user_mailer/
│       │   ├── welcome_email.html.erb
│       │   └── welcome_email.text.erb
│       └── users/
│           └── new.html.erb
├── config/
│   ├── environments/
│   ├── application.rb
│   ├── routes.rb
│   └── database.yml
├── db/
│   └── migrate/
│       └── 20250930113633_create_users.rb
├── test/
│   ├── controllers/
│   ├── mailers/
│   └── models/
├── Dockerfile
├── Gemfile
└── README.md
```

## 🚀 Key Technologies

- **Rails 8.0**: Latest Rails framework
- **Solid Queue**: Modern background job processing
- **Solid Cache**: Database-backed caching
- **Solid Cable**: Database-backed Action Cable
- **Propshaft**: Modern asset pipeline
- **Puma**: High-performance web server
- **SQLite**: Lightweight database
- **Kamal**: Modern deployment tool
- **Thruster**: HTTP acceleration

## 🔄 Workflow

1. User visits the registration page (`/`)
2. User fills out the registration form with name and email
3. Upon successful registration:
   - User record is saved to the database
   - Welcome email is sent immediately
   - User is redirected with a success message
4. Email delivery is handled by Solid Queue in the background

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🆘 Support

If you encounter any issues or have questions:

1. Check the [Rails Guides](https://guides.rubyonrails.org/) for general Rails help
2. Review the [Action Mailer documentation](https://guides.rubyonrails.org/action_mailer_basics.html)
3. Open an issue in this repository

## 📞 Contact

- **Repository**: mailer_project
- **Owner**: devFelipeAlmeida
- **Current Branch**: main

---

Built with ❤️ using Ruby on Rails
