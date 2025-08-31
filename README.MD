# Library Management API

A modern RESTful API for library management built with Clean Architecture, CQRS pattern, ASP.NET Core Identity, and JWT authentication. The system supports comprehensive book and author management, user administration, and external service integration.

## 🚀 Key Features

- **📚 Library Management** - Complete book, author, and relationship management
- **👥 User System** - ASP.NET Core Identity with role-based access control
- **🔐 JWT Authentication** - Secure token-based authentication
- **📖 Interactive API Documentation** - Comprehensive Swagger/OpenAPI documentation
- **🏗️ Clean Architecture** - Domain-driven design with clear separation of concerns
- **⚡ CQRS + Repository Pattern** - Optimized architecture for commands and queries
- **🌐 External API Integration** - Integration with JSONPlaceholder for demo data
- **📧 Email System** - Notification and email service system
- **🔄 SignalR Support** - Real-time communication capabilities (prepared)

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                 Presentation Layer (API)                    │
│               Controllers + SignalR Hubs                    │
├─────────────────────────────────────────────────────────────┤
│                   Application Layer                         │
│           Commands, Queries, Handlers, Services             │
├─────────────────────────────────────────────────────────────┤
│                     Domain Layer                            │
│            Entities, Business Rules, Interfaces             │
├─────────────────────────────────────────────────────────────┤
│                 Infrastructure Layer                        │
│          Database, External APIs, Repositories              │
└─────────────────────────────────────────────────────────────┘
```

## 📁 Project Structure

### **🎯 Application Layer**

#### **Commands (Data Modification Operations)**
```
Commands/
├── UserCommands/                    # User management commands
├── BookCommands/                    # Book management commands
├── AuthorCommands/                  # Author management commands
└── Shared/                          # Shared command components
```

#### **Queries (Data Retrieval Operations)**
```
Queries/
├── PlaceholderQuery/               # External API integration
│   └── GetPlaceholderPostsQuery.cs # JSONPlaceholder posts retrieval
├── UserQuery/                      # User-related queries
├── BookQuery/                      # Book-related queries
└── AuthorQuery/                    # Author-related queries
```

#### **Shared Components**
```
Shared/
├── Command.cs                      # Base command interface
├── CommandExecutor.cs              # Command execution logic
├── Query.cs                        # Base query interface
├── QueryExecutor.cs                # Query execution logic
├── ResponseHelper.cs               # API response utilities
├── TokenHelper.cs                  # JWT token utilities
└── DI.cs                          # Dependency injection configuration
```

### **🎭 Domain Layer**

#### **Business Entities**
```
Domain/
├── AuthorEntity/                   # Author domain
│   ├── IRepository/Author.cs       # Author repository interface
│   └── Author.cs                   # Author entity model
├── BookEntity/                     # Book domain
│   ├── IRepository/Book.cs         # Book repository interface
│   └── Book.cs                     # Book entity model
├── BookAuthorEntity/               # Book-Author relationship (Many-to-Many)
│   ├── IRepository/BookAuthor.cs   # Junction table interface
│   └── BookAuthor.cs               # Relationship entity
├── UserEntity/                     # User domain
│   ├── IRepository/User.cs         # User repository interface
│   └── User.cs                     # Extended user model
├── RoleEntity/                     # Role management
│   └── ApplicationRole.cs          # Custom Identity role
├── MailModel/                      # Email system
│   ├── IRepository/SendMailRequest.cs
│   └── SendMailRequest.cs          # Email request model
└── FileEntity/                     # File system
    ├── IRepository/FileClass.cs
    └── FileClass.cs                # File entity model
```

#### **Shared Domain Components**
```
Shared/
├── CommandExecutionResult.cs       # Command execution results
├── QueryExecutionResult.cs         # Query execution results
├── Error.cs                        # Error handling
├── IsNullHelper.cs                 # Null checking utilities
└── PasswordHelper.cs               # Password security utilities
```

### **🏭 Infrastructure Layer**

#### **Database Implementation**
```
Infrastructure/
├── DB/
│   └── ApplicationDbContext.cs     # EF Core context with Identity
├── Migrations/                     # Database migrations
└── Repositories/                   # Repository implementations
    ├── AuthorRepository.cs         # Author data operations
    ├── BaseRepository.cs           # Generic repository base
    ├── BookAuthorRepository.cs     # Relationship operations
    ├── BookRepository.cs           # Book data operations
    ├── FileClassRepository.cs      # File operations
    ├── RoleRepository.cs           # Role operations
    ├── SendNotificationRepository.cs # Email operations
    └── UserRepository.cs           # User data operations
```

### **🌐 Interface Layer**

#### **API Controllers**
```
Controllers/
├── AuthorController.cs             # Author management API
├── BookAuthorController.cs         # Book-Author relationship API
├── BookController.cs               # Book management API
├── HomeController.cs               # Main controller
└── UserController.cs               # User management API
```

#### **MVC Web Interface (Additional)**
```
LibrayAppMVC/                       # Web interface
├── Controllers/                    # MVC controllers
├── Models/                         # View models
│   ├── AuthorDetailsViewModel.cs   # Author view model
│   ├── BookDetailsViewModel.cs     # Book view model
│   └── ErrorViewModel.cs           # Error view model
└── Views/                          # Razor pages
    ├── Author/                     # Author pages
    ├── Book/                       # Book pages
    ├── Home/                       # Main pages
    ├── Shared/                     # Shared components
    └── User/                       # User pages
```

## 🛠️ Technology Stack

- **Framework**: ASP.NET Core 6.0+
- **Authentication**: ASP.NET Core Identity + JWT
- **Database**: SQL Server + Entity Framework Core
- **Real-time**: SignalR (configured)
- **Documentation**: Swagger/OpenAPI 3.0
- **Architecture**: Clean Architecture + CQRS + Repository Pattern
- **Frontend**: MVC Razor Pages (optional)
- **Testing**: Unit Tests + Integration Tests
- **External APIs**: HTTPClient for external integrations
- **Email**: SMTP integration ready

## 🗄️ Data Model

### **Core Entities:**

#### **User (Extended Identity User)**
```csharp
public class User : IdentityUser  // Extends standard IdentityUser
{
    public string FirstName { get; set; }    // First name
    public string LastName { get; set; }     // Last name
    public string PNumber { get; set; }      // Personal number
    public bool IsActive { get; set; }       // Account status
    // + Standard Identity fields (Email, Password, etc.)
}
```

#### **Book Entity**
```csharp
public class Book 
{
    public int Id { get; set; }              // Book ID
    public string Title { get; set; }        // Book title
    public string ISBN { get; set; }         // ISBN code
    public DateTime PublishedDate { get; set; } // Publication date
    public List<BookAuthor> BookAuthors { get; set; } // Author relationships
}
```

#### **Author Entity**
```csharp
public class Author 
{
    public int Id { get; set; }              // Author ID
    public string FirstName { get; set; }    // First name
    public string LastName { get; set; }     // Last name
    public DateTime BirthDate { get; set; }  // Birth date
    public List<BookAuthor> BookAuthors { get; set; } // Book relationships
}
```

#### **BookAuthor (Many-to-Many Junction)**
```csharp
public class BookAuthor 
{
    public int BookId { get; set; }          // Book ID
    public Book Book { get; set; }           // Navigation property
    public int AuthorId { get; set; }        // Author ID
    public Author Author { get; set; }       // Navigation property
}
```

## 🔐 Security System

### **ASP.NET Core Identity Integration**
```csharp
public class ApplicationDbContext : IdentityDbContext<User, ApplicationRole, string>
```

**Features:**
- **User Roles** - RootAdmin, User
- **Password Management** - Hashing, validation, policies
- **Email Confirmation** - Optional feature
- **Lockout System** - Account lockout on failed attempts

### **JWT Configuration**
```csharp
options.TokenValidationParameters = new TokenValidationParameters
{
    ValidateIssuer = true,           // Validate token issuer
    ValidateAudience = true,         // Validate token audience  
    ValidateLifetime = true,         // Validate token expiration
    ValidateIssuerSigningKey = true, // Validate signing key
    ClockSkew = TimeSpan.Zero        // No time tolerance
};
```

### **Seeded Data (Default Admin)**
```csharp
// Default administrator account:
Email: "SuperAdmin@gmail.com"
Password: "Password@123"  // Hashed
Role: "RootAdmin"
```

## 🔧 Installation & Setup

### **Prerequisites:**
- .NET 6.0 SDK or later
- SQL Server (LocalDB/Express/Full)
- Visual Studio 2022 or VS Code

### **Quick Start:**

1. **Clone Repository**
```bash
git clone <your-repository>
cd LibrayApp
```

2. **Configure Database**
Update `appsettings.json`:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=LibraryDb;Trusted_Connection=true;"
  },
  "Swagger": {
    "Title": "Library Management API",
    "OnlyDevelopment": false
  }
}
```

3. **Apply Migrations**
```bash
dotnet ef database update
```

4. **Run Application**
```bash
dotnet run
```

5. **Access Interfaces**
- **API Documentation**: `https://localhost:5001/swagger`
- **Web Interface**: `https://localhost:5001` (MVC)
- **SignalR Hub**: `https://localhost:5001/hubs` (prepared)

## 📚 API Endpoints

### **Authentication & Users**
```http
POST   /api/auth/login              # User authentication
POST   /api/auth/register           # User registration
GET    /api/users                   # List users
GET    /api/users/{id}              # Get user by ID
PUT    /api/users/{id}              # Update user
DELETE /api/users/{id}              # Delete user
```

### **Books Management**
```http
GET    /api/books                   # List all books
GET    /api/books/{id}              # Get book by ID
POST   /api/books                   # Create new book
PUT    /api/books/{id}              # Update book
DELETE /api/books/{id}              # Delete book
GET    /api/books/author/{authorId} # Get books by author
```

### **Authors Management**
```http
GET    /api/authors                 # List all authors
GET    /api/authors/{id}            # Get author by ID
POST   /api/authors                 # Create new author
PUT    /api/authors/{id}            # Update author
DELETE /api/authors/{id}            # Delete author
GET    /api/authors/book/{bookId}   # Get authors by book
```

### **Book-Author Relations**
```http
GET    /api/bookauthors             # List book-author relationships
POST   /api/bookauthors             # Create relationship
DELETE /api/bookauthors/{bookId}/{authorId} # Remove relationship
```

### **External Integration**
```http
GET    /api/placeholder/posts/{userId}  # Get user posts from JSONPlaceholder
```

## 🔐 Security & Role System

### **Predefined Roles:**
- **RootAdmin** - Full system access and administration
- **User** - Basic user permissions

### **Default Administrator:**
```
Email: SuperAdmin@gmail.com
Password: Password@123
Role: RootAdmin
```

### **JWT Authentication Flow:**
1. **Login** → Receive JWT token
2. **API Requests** → Include token in `Authorization: Bearer <token>` header
3. **Token Validation** → Verify signature and expiration
4. **Access Control** → Role-based authorization

## 🗄️ Database Schema

### **Core Tables:**

#### **AspNetUsers (Extended)**
```sql
Id (string, PK)
UserName (string)
Email (string)
PasswordHash (string)
FirstName (string)          -- Additional field
LastName (string)           -- Additional field  
PNumber (string)            -- Personal number
IsActive (bool)             -- Account status
-- + Standard Identity fields
```

#### **Books**
```sql
Id (int, PK)
Title (string)
ISBN (string)
PublishedDate (datetime)
-- Additional book fields
```

#### **Authors**  
```sql
Id (int, PK)
FirstName (string)
LastName (string)
BirthDate (datetime)
-- Additional author fields
```

#### **BookAuthors (Many-to-Many)**
```sql
BookId (int, FK) ─┐
AuthorId (int, FK)├─ Composite PK
                  └─ Book ↔ Author relationship
```

### **Identity Tables:**
- `AspNetRoles` - System roles
- `AspNetUserRoles` - User-role relationships
- `AspNetUserClaims` - User claims
- `AspNetRoleClaims` - Role claims

## ⚙️ Configuration

### **appsettings.json Structure:**
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=...;Database=LibraryDb;..."
  },
  "Swagger": {
    "Title": "Library Management API",
    "OnlyDevelopment": false
  },
  "JWT": {
    "Issuer": "LibraryApp",
    "Audience": "LibraryUsers", 
    "SecretKey": "your-secret-key"
  }
}
```

### **CORS Configuration:**
```csharp
app.UseCors("AllowOrigin");  // Allows cross-origin requests
```

### **Auto-Migration:**
```csharp
// Automatic migration application on startup:
var dbContext = services.GetRequiredService<ApplicationDbContext>();
dbContext.Database.Migrate();
```

## 🔄 CQRS Implementation Examples

### **Command Example (Create Book):**
```csharp
public class CreateBookCommand : Command<Book>
{
    public string Title { get; set; }
    public string ISBN { get; set; }
    public DateTime PublishedDate { get; set; }
    public List<int> AuthorIds { get; set; }
    
    public override async Task<CommandExecutionResult<Book>> Execute()
    {
        // 1. Validation
        if (string.IsNullOrEmpty(Title))
            return await Fail("Book title is required");
            
        // 2. Create book
        var book = new Book { 
            Title = Title, 
            ISBN = ISBN, 
            PublishedDate = PublishedDate 
        };
        
        // 3. Save to database
        await _bookRepository.AddAsync(book);
        
        // 4. Create author relationships
        foreach(var authorId in AuthorIds)
        {
            await _bookAuthorRepository.AddAsync(new BookAuthor {
                BookId = book.Id,
                AuthorId = authorId
            });
        }
        
        return await Ok(book);
    }
}
```

### **Query Example (Get Books by Author):**
```csharp
public class GetBooksByAuthorQuery : Query<List<Book>>
{
    public int AuthorId { get; set; }
    
    public override async Task<QueryExecutionResult<List<Book>>> Execute()
    {
        // Get books through junction table
        var books = await _context.BookAuthors
            .Where(ba => ba.AuthorId == AuthorId)
            .Include(ba => ba.Book)
            .Select(ba => ba.Book)
            .ToListAsync();
            
        return await Ok(books);
    }
}
```

## 🌐 External API Integration

### **JSONPlaceholder Integration:**
```csharp
// Get user posts from external API
public class GetPlaceholderPostsQuery : Query<List<Post>>
{
    public int userId { get; set; }
    
    public override async Task<QueryExecutionResult<List<Post>>> Execute()
    {
        // 1. Validate user exists in local database
        if (_appContext.Users.FirstOrDefault(x => x.Id == userId).IsNull()) 
            return await Fail("Record not found");
            
        // 2. HTTP request to external API
        string apiUrl = $"https://jsonplaceholder.typicode.com/posts?userId={userId}";
        using HttpClient httpClient = new();
        var response = await httpClient.GetAsync(apiUrl);
        
        // 3. Process response and fetch comments
        if (response.IsSuccessStatusCode)
        {
            string content = await response.Content.ReadAsStringAsync();
            var posts = JsonSerializer.Deserialize<List<Post>>(content);
            
            // Fetch comments for each post
            foreach (var post in posts)
            {
                var commentsUrl = $"https://jsonplaceholder.typicode.com/comments?postId={post.id}";
                // ... fetch and attach comments
            }
            
            return await Ok(posts);
        }
        
        return await Fail($"External API Error: {response.StatusCode}");
    }
}
```

**Integration Features:**
- **Local validation** before external API calls
- **Error handling** for network failures
- **Data aggregation** from multiple endpoints
- **JSON deserialization** with proper mapping

## 📧 Email System

### **Mail Service Integration:**
```csharp
public class SendMailRequest 
{
    public string To { get; set; }           // Recipient email
    public string Subject { get; set; }      // Email subject
    public string Body { get; set; }         // Email content
    public bool IsHtml { get; set; }         // HTML format flag
}
```

**Capabilities:**
- Notification sending
- HTML/Text formats
- SMTP integration ready

## 🔄 SignalR Real-time Features

### **Prepared Functionality:**
```csharp
builder.Services.AddSignalR();  // Service registered
// app.MapHub<Hubs>("/hubs");  // Hub endpoint (commented)
```

**Potential Use Cases:**
- Real-time notifications for new books
- User online status
- Live catalog updates
- Chat functionality for library users

## 🧪 Testing Strategy

### **Unit Tests Structure:**
```
Store-Tests/
├── Attributes/                     # Test attributes
├── RepositoriesUnitTests/          # Repository tests
│   ├── CategoryRepositoryTest.cs   # Category tests
│   ├── ContactInfoRepositoryTest.cs # Contact tests
│   └── ...                         # Other repository tests
├── TestCaseOrders/                 # Test execution order
└── UnitTestBase.cs                 # Base test class
```

**Testing Approaches:**
- **Repository Layer Testing** - Data access validation
- **Command/Query Testing** - Business logic verification
- **Integration Testing** - End-to-end API testing
- **External API Mocking** - Reliable testing without external dependencies

## 🚀 Deployment & Production

### **Development:**
```bash
dotnet run --environment Development
# Swagger: https://localhost:5001/swagger
# Web UI: https://localhost:5001
```

### **Production:**
```bash
dotnet publish -c Release -o ./publish
dotnet ./publish/LibrayApp.dll --environment Production
```

### **Docker Support:**
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:6.0
COPY ./publish /app
WORKDIR /app
EXPOSE 80
EXPOSE 443
ENTRYPOINT ["dotnet", "LibrayApp.dll"]
```

### **Environment Configuration:**
- **Development** - Full Swagger UI enabled
- **Production** - Configurable Swagger access
- **Auto-migration** - Database updates on startup
- **CORS** - Cross-origin support for web clients

## 📊 API Response Formats

### **Success Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "title": "Clean Code",
    "isbn": "978-0132350884",
    "publishedDate": "2008-08-01T00:00:00Z",
    "authors": [
      {
        "id": 1,
        "firstName": "Robert",
        "lastName": "Martin",
        "birthDate": "1952-12-05T00:00:00Z"
      }
    ]
  },
  "message": "Book retrieved successfully"
}
```

### **Error Response:**
```json
{
  "success": false,
  "error": {
    "code": "BOOK_NOT_FOUND",
    "message": "Book with specified ID was not found"
  }
}
```

### **External API Response (JSONPlaceholder):**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "userId": 1,
      "title": "Post Title",
      "body": "Post content...",
      "comments": [
        {
          "id": 1,
          "postId": 1,
          "name": "Commenter Name",
          "email": "user@example.com",
          "body": "Comment text..."
        }
      ]
    }
  ]
}
```

## 🔧 Development Commands

```bash
# Build project
dotnet build

# Run tests
dotnet test

# Create migration
dotnet ef migrations add MigrationName

# Apply migrations
dotnet ef database update

# Publish application
dotnet publish -c Release

# Run with specific environment
dotnet run --environment Production
```

## 📋 Business Workflows

### **Library Management Workflow:**
1. **Admin creates authors** → Author entities in database
2. **Admin adds books** → Book entities with ISBN and publication info
3. **System creates relationships** → Many-to-Many BookAuthor relationships
4. **Users can browse** → Query books by author, search by title/ISBN
5. **Activity tracking** → All actions logged through Identity system

### **User Management Workflow:**
1. **Registration** → New user account creation
2. **Role assignment** → Admin assigns appropriate roles
3. **Authentication** → JWT token-based login
4. **Authorization** → Role-based access to different features
5. **Activity logging** → User actions tracked and audited

## ⚠️ Code Quality Considerations

### **Current Implementation Strengths:**
- ✅ Clean Architecture separation
- ✅ CQRS pattern implementation
- ✅ Identity integration
- ✅ External API integration
- ✅ Comprehensive error handling

### **Potential Improvements:**
- **HttpClient Factory** - Use `IHttpClientFactory` instead of `new HttpClient()`
- **N+1 Problem** - Optimize multiple HTTP requests in queries
- **Async Patterns** - Ensure all database operations are async
- **Caching** - Add caching for frequently accessed data
- **Logging** - Implement structured logging with Serilog

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

## 📞 Support & Troubleshooting

### **Common Issues:**

**1. Database Connection Errors:**
- Verify connection string in appsettings.json
- Ensure SQL Server is running
- Apply migrations: `dotnet ef database update`

**2. JWT Token Issues:**
- Check token expiration
- Verify secret key configuration
- Ensure proper header format: `Bearer <token>`

**3. External API Errors:**
- Check internet connectivity
- Verify JSONPlaceholder API availability
- Monitor external service rate limits

**4. Identity System Issues:**
- Verify user roles are properly seeded
- Check password policy compliance
- Ensure email uniqueness constraints

## 🏷️ Project Information

- **Version**: 1.0
- **Status**: Production Ready
- **License**: MIT
- **Platform**: Cross-platform (.NET Core)
- **Database**: SQL Server + Entity Framework Core
- **Architecture**: Clean Architecture + CQRS + Repository Pattern
- **Frontend**: API + Optional MVC Web Interface

---

**Built with ❤️ using modern .NET practices and Clean Architecture principles**