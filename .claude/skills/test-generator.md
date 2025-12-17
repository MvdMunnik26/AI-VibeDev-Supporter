# Test Generator Skill

## Purpose
Generate comprehensive unit tests, integration tests, E2E tests, and performance tests for any codebase, following testing best practices and using appropriate frameworks for each language.

## When to Use
- When adding new features or functionality
- Before refactoring existing code
- Implementing TDD (Test-Driven Development)
- Improving test coverage
- After fixing bugs (regression tests)
- Setting up CI/CD pipelines
- Reviewing code that lacks tests

## What This Skill Generates

### 1. Unit Tests
- Individual function/method testing
- Component isolation testing
- Mock external dependencies
- Edge case coverage
- Error handling validation
- Input/output verification

### 2. Integration Tests
- Module interaction testing
- API endpoint testing
- Database integration
- Third-party service integration
- Authentication/authorization flows
- Data flow between components

### 3. End-to-End Tests
- Complete user workflows
- UI interaction testing
- Full-stack scenarios
- Cross-browser testing
- Mobile responsiveness
- Real environment simulation

### 4. Performance Tests
- Load testing
- Stress testing
- Response time validation
- Resource usage monitoring
- Scalability testing
- Bottleneck identification

### 5. Security Tests
- Authentication bypass attempts
- Input validation testing
- SQL injection prevention
- XSS vulnerability checks
- CSRF token validation
- Authorization boundary testing

## Testing Frameworks by Language

### JavaScript/TypeScript
**Unit & Integration:**
- **Jest** (recommended) - Full-featured, built-in mocking
- **Mocha** + Chai - Flexible, minimal
- **Vitest** - Fast, Vite-powered
- **Jasmine** - Behavior-driven

**E2E:**
- **Playwright** (recommended) - Modern, cross-browser
- **Cypress** - Developer-friendly, great DX
- **Puppeteer** - Chrome/Chromium focused
- **TestCafe** - No WebDriver needed

**Example (Jest):**
```javascript
// userService.test.js
import { getUserById, createUser } from './userService';
import { db } from './database';

jest.mock('./database');

describe('UserService', () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  describe('getUserById', () => {
    it('should return user when found', async () => {
      const mockUser = { id: 1, name: 'John Doe', email: 'john@example.com' };
      db.query.mockResolvedValue([mockUser]);

      const result = await getUserById(1);

      expect(result).toEqual(mockUser);
      expect(db.query).toHaveBeenCalledWith(
        'SELECT * FROM users WHERE id = ?',
        [1]
      );
    });

    it('should throw error when user not found', async () => {
      db.query.mockResolvedValue([]);

      await expect(getUserById(999)).rejects.toThrow('User not found');
    });

    it('should handle database errors', async () => {
      db.query.mockRejectedValue(new Error('Database connection failed'));

      await expect(getUserById(1)).rejects.toThrow('Database connection failed');
    });
  });

  describe('createUser', () => {
    it('should create user with valid data', async () => {
      const userData = { name: 'Jane Doe', email: 'jane@example.com' };
      const mockCreatedUser = { id: 2, ...userData };
      db.query.mockResolvedValue({ insertId: 2 });

      const result = await createUser(userData);

      expect(result).toEqual(mockCreatedUser);
    });

    it('should reject duplicate email', async () => {
      const userData = { name: 'Jane', email: 'existing@example.com' };
      db.query.mockRejectedValue(new Error('Duplicate entry'));

      await expect(createUser(userData)).rejects.toThrow('Email already exists');
    });

    it('should validate required fields', async () => {
      await expect(createUser({})).rejects.toThrow('Name is required');
      await expect(createUser({ name: 'John' })).rejects.toThrow('Email is required');
    });

    it('should validate email format', async () => {
      await expect(
        createUser({ name: 'John', email: 'invalid-email' })
      ).rejects.toThrow('Invalid email format');
    });
  });
});
```

### Python
**Unit & Integration:**
- **pytest** (recommended) - Powerful, simple syntax
- **unittest** - Built-in, standard library
- **nose2** - Extends unittest

**E2E:**
- **Selenium** - Web automation
- **Robot Framework** - Keyword-driven

**Example (pytest):**
```python
# test_user_service.py
import pytest
from unittest.mock import Mock, patch, AsyncMock
from user_service import UserService, User
from exceptions import UserNotFoundError, ValidationError

@pytest.fixture
def db_mock():
    """Mock database connection"""
    return Mock()

@pytest.fixture
def user_service(db_mock):
    """Create UserService instance with mocked db"""
    return UserService(db_mock)

class TestUserService:
    """Test suite for UserService"""

    def test_get_user_by_id_success(self, user_service, db_mock):
        """Should return user when found"""
        # Arrange
        mock_user_data = {'id': 1, 'name': 'John Doe', 'email': 'john@example.com'}
        db_mock.query.return_value = [mock_user_data]

        # Act
        result = user_service.get_user_by_id(1)

        # Assert
        assert result.id == 1
        assert result.name == 'John Doe'
        assert result.email == 'john@example.com'
        db_mock.query.assert_called_once_with(
            'SELECT * FROM users WHERE id = ?', (1,)
        )

    def test_get_user_by_id_not_found(self, user_service, db_mock):
        """Should raise error when user not found"""
        # Arrange
        db_mock.query.return_value = []

        # Act & Assert
        with pytest.raises(UserNotFoundError, match='User not found'):
            user_service.get_user_by_id(999)

    def test_create_user_success(self, user_service, db_mock):
        """Should create user with valid data"""
        # Arrange
        user_data = {'name': 'Jane Doe', 'email': 'jane@example.com'}
        db_mock.execute.return_value = Mock(lastrowid=2)

        # Act
        result = user_service.create_user(user_data)

        # Assert
        assert result.id == 2
        assert result.name == 'Jane Doe'
        assert result.email == 'jane@example.com'

    @pytest.mark.parametrize('invalid_data,expected_error', [
        ({}, 'Name is required'),
        ({'name': 'John'}, 'Email is required'),
        ({'name': 'John', 'email': 'invalid'}, 'Invalid email format'),
        ({'name': '', 'email': 'test@example.com'}, 'Name cannot be empty'),
    ])
    def test_create_user_validation(self, user_service, invalid_data, expected_error):
        """Should validate user data before creation"""
        with pytest.raises(ValidationError, match=expected_error):
            user_service.create_user(invalid_data)

    @patch('user_service.send_welcome_email')
    def test_create_user_sends_welcome_email(self, mock_email, user_service, db_mock):
        """Should send welcome email after user creation"""
        # Arrange
        user_data = {'name': 'Jane', 'email': 'jane@example.com'}
        db_mock.execute.return_value = Mock(lastrowid=2)

        # Act
        user_service.create_user(user_data)

        # Assert
        mock_email.assert_called_once_with('jane@example.com')
```

### Java
**Unit & Integration:**
- **JUnit 5** (recommended) - Modern, powerful
- **TestNG** - Flexible configuration
- **Mockito** - Mocking framework

**Example (JUnit 5 + Mockito):**
```java
// UserServiceTest.java
import org.junit.jupiter.api.*;
import org.mockito.*;
import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

class UserServiceTest {

    @Mock
    private Database database;

    @InjectMocks
    private UserService userService;

    @BeforeEach
    void setUp() {
        MockitoAnnotations.openMocks(this);
    }

    @Nested
    @DisplayName("getUserById tests")
    class GetUserByIdTests {

        @Test
        @DisplayName("Should return user when found")
        void shouldReturnUserWhenFound() {
            // Arrange
            User mockUser = new User(1L, "John Doe", "john@example.com");
            when(database.query(anyString(), eq(1L))).thenReturn(Optional.of(mockUser));

            // Act
            User result = userService.getUserById(1L);

            // Assert
            assertNotNull(result);
            assertEquals(1L, result.getId());
            assertEquals("John Doe", result.getName());
            verify(database).query("SELECT * FROM users WHERE id = ?", 1L);
        }

        @Test
        @DisplayName("Should throw exception when user not found")
        void shouldThrowExceptionWhenNotFound() {
            // Arrange
            when(database.query(anyString(), eq(999L))).thenReturn(Optional.empty());

            // Act & Assert
            assertThrows(UserNotFoundException.class, () -> {
                userService.getUserById(999L);
            });
        }
    }

    @Nested
    @DisplayName("createUser tests")
    class CreateUserTests {

        @Test
        @DisplayName("Should create user with valid data")
        void shouldCreateUserWithValidData() {
            // Arrange
            UserDto userDto = new UserDto("Jane Doe", "jane@example.com");
            User createdUser = new User(2L, "Jane Doe", "jane@example.com");
            when(database.insert(any(User.class))).thenReturn(createdUser);

            // Act
            User result = userService.createUser(userDto);

            // Assert
            assertNotNull(result);
            assertEquals(2L, result.getId());
            verify(database).insert(any(User.class));
        }

        @ParameterizedTest
        @DisplayName("Should validate required fields")
        @CsvSource({
            "'', 'jane@example.com', 'Name is required'",
            "'Jane', '', 'Email is required'",
            "'Jane', 'invalid', 'Invalid email format'"
        })
        void shouldValidateRequiredFields(String name, String email, String expectedError) {
            // Arrange
            UserDto userDto = new UserDto(name, email);

            // Act & Assert
            ValidationException exception = assertThrows(
                ValidationException.class,
                () -> userService.createUser(userDto)
            );
            assertTrue(exception.getMessage().contains(expectedError));
        }
    }
}
```

### Go
**Unit & Integration:**
- **testing** (built-in) - Standard library
- **testify** - Assertions and mocking
- **gomock** - Mock generation

**Example (Go testing + testify):**
```go
// user_service_test.go
package service

import (
    "errors"
    "testing"
    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/mock"
)

// MockDatabase is a mock of Database interface
type MockDatabase struct {
    mock.Mock
}

func (m *MockDatabase) Query(query string, args ...interface{}) (*User, error) {
    ret := m.Called(query, args)
    if ret.Get(0) == nil {
        return nil, ret.Error(1)
    }
    return ret.Get(0).(*User), ret.Error(1)
}

func TestGetUserById(t *testing.T) {
    tests := []struct {
        name        string
        userId      int
        mockReturn  *User
        mockError   error
        expectError bool
        errorMsg    string
    }{
        {
            name:   "should return user when found",
            userId: 1,
            mockReturn: &User{
                ID:    1,
                Name:  "John Doe",
                Email: "john@example.com",
            },
            mockError:   nil,
            expectError: false,
        },
        {
            name:        "should return error when user not found",
            userId:      999,
            mockReturn:  nil,
            mockError:   errors.New("user not found"),
            expectError: true,
            errorMsg:    "user not found",
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            // Arrange
            mockDB := new(MockDatabase)
            mockDB.On("Query", "SELECT * FROM users WHERE id = ?", mock.Anything).
                Return(tt.mockReturn, tt.mockError)

            service := NewUserService(mockDB)

            // Act
            result, err := service.GetUserById(tt.userId)

            // Assert
            if tt.expectError {
                assert.Error(t, err)
                assert.Contains(t, err.Error(), tt.errorMsg)
                assert.Nil(t, result)
            } else {
                assert.NoError(t, err)
                assert.NotNil(t, result)
                assert.Equal(t, tt.userId, result.ID)
            }

            mockDB.AssertExpectations(t)
        })
    }
}

func TestCreateUser(t *testing.T) {
    t.Run("should create user with valid data", func(t *testing.T) {
        // Arrange
        mockDB := new(MockDatabase)
        userData := &UserInput{
            Name:  "Jane Doe",
            Email: "jane@example.com",
        }
        expectedUser := &User{ID: 2, Name: "Jane Doe", Email: "jane@example.com"}

        mockDB.On("Insert", mock.AnythingOfType("*User")).Return(expectedUser, nil)

        service := NewUserService(mockDB)

        // Act
        result, err := service.CreateUser(userData)

        // Assert
        assert.NoError(t, err)
        assert.NotNil(t, result)
        assert.Equal(t, 2, result.ID)
        mockDB.AssertExpectations(t)
    })
}
```

### C# / .NET
**Unit & Integration:**
- **xUnit** (recommended) - Modern, clean
- **NUnit** - Popular, feature-rich
- **MSTest** - Microsoft standard
- **Moq** - Mocking library

**Example (xUnit + Moq):**
```csharp
// UserServiceTests.cs
using Xunit;
using Moq;
using FluentAssertions;

public class UserServiceTests
{
    private readonly Mock<IDatabase> _mockDatabase;
    private readonly UserService _userService;

    public UserServiceTests()
    {
        _mockDatabase = new Mock<IDatabase>();
        _userService = new UserService(_mockDatabase.Object);
    }

    [Fact]
    public async Task GetUserById_WhenUserExists_ReturnsUser()
    {
        // Arrange
        var expectedUser = new User { Id = 1, Name = "John Doe", Email = "john@example.com" };
        _mockDatabase
            .Setup(db => db.QueryAsync<User>(It.IsAny<string>(), It.IsAny<object>()))
            .ReturnsAsync(expectedUser);

        // Act
        var result = await _userService.GetUserByIdAsync(1);

        // Assert
        result.Should().NotBeNull();
        result.Id.Should().Be(1);
        result.Name.Should().Be("John Doe");
        _mockDatabase.Verify(db => db.QueryAsync<User>(
            "SELECT * FROM users WHERE id = @Id",
            It.Is<object>(p => p.GetType().GetProperty("Id").GetValue(p).Equals(1))
        ), Times.Once);
    }

    [Theory]
    [InlineData(null, "jane@example.com", "Name is required")]
    [InlineData("Jane", null, "Email is required")]
    [InlineData("Jane", "invalid", "Invalid email format")]
    public async Task CreateUser_WithInvalidData_ThrowsValidationException(
        string name, string email, string expectedError)
    {
        // Arrange
        var userData = new UserDto { Name = name, Email = email };

        // Act
        Func<Task> act = async () => await _userService.CreateUserAsync(userData);

        // Assert
        await act.Should().ThrowAsync<ValidationException>()
            .WithMessage($"*{expectedError}*");
    }
}
```

### Ruby
**Unit & Integration:**
- **RSpec** (recommended) - BDD style
- **Minitest** - Built-in, lightweight

**Example (RSpec):**
```ruby
# spec/user_service_spec.rb
require 'spec_helper'

RSpec.describe UserService do
  let(:database) { double('Database') }
  let(:service) { UserService.new(database) }

  describe '#get_user_by_id' do
    context 'when user exists' do
      it 'returns the user' do
        user_data = { id: 1, name: 'John Doe', email: 'john@example.com' }
        allow(database).to receive(:query).with('SELECT * FROM users WHERE id = ?', 1)
                                          .and_return([user_data])

        result = service.get_user_by_id(1)

        expect(result[:id]).to eq(1)
        expect(result[:name]).to eq('John Doe')
      end
    end

    context 'when user does not exist' do
      it 'raises UserNotFoundError' do
        allow(database).to receive(:query).and_return([])

        expect { service.get_user_by_id(999) }.to raise_error(UserNotFoundError)
      end
    end
  end

  describe '#create_user' do
    it 'creates user with valid data' do
      user_data = { name: 'Jane Doe', email: 'jane@example.com' }
      allow(database).to receive(:insert).and_return({ id: 2, **user_data })

      result = service.create_user(user_data)

      expect(result[:id]).to eq(2)
      expect(database).to have_received(:insert)
    end

    it 'validates required fields' do
      expect { service.create_user({}) }.to raise_error(ValidationError, /Name is required/)
    end
  end
end
```

## Test Structure and Best Practices

### AAA Pattern (Arrange-Act-Assert)
```javascript
test('should calculate total with tax', () => {
  // Arrange - Setup test data and conditions
  const price = 100;
  const taxRate = 0.1;
  const calculator = new PriceCalculator();

  // Act - Execute the function being tested
  const result = calculator.calculateTotal(price, taxRate);

  // Assert - Verify the result
  expect(result).toBe(110);
});
```

### Test Naming Conventions
```javascript
// Good: Descriptive test names
describe('ShoppingCart', () => {
  it('should add item to cart when valid product provided', () => { ... });
  it('should throw error when adding item with negative quantity', () => { ... });
  it('should calculate correct total with multiple items', () => { ... });
});

// Bad: Vague test names
describe('ShoppingCart', () => {
  it('works', () => { ... });
  it('test cart', () => { ... });
  it('handles items', () => { ... });
});
```

### One Assertion per Test (Guidelines)
```javascript
// Preferred: Single logical assertion
test('should create user with correct properties', () => {
  const user = createUser({ name: 'John', email: 'john@example.com' });

  expect(user).toEqual({
    name: 'John',
    email: 'john@example.com',
    id: expect.any(Number),
    createdAt: expect.any(Date)
  });
});

// Acceptable: Multiple related assertions
test('should validate email format', () => {
  expect(isValidEmail('test@example.com')).toBe(true);
  expect(isValidEmail('invalid')).toBe(false);
  expect(isValidEmail('')).toBe(false);
});
```

### Test Isolation
```javascript
// Good: Each test is independent
describe('UserService', () => {
  beforeEach(() => {
    // Fresh setup for each test
    database.clear();
    cache.flush();
  });

  test('first test', () => { ... });
  test('second test', () => { ... }); // Not affected by first test
});

// Bad: Tests depend on each other
describe('UserService', () => {
  let user;

  test('create user', () => {
    user = createUser(); // Side effect
  });

  test('update user', () => {
    updateUser(user); // Depends on previous test
  });
});
```

## Mocking and Stubbing

### When to Mock
- External API calls
- Database operations
- File system operations
- Time-dependent code
- Random number generation
- Third-party services
- Slow operations

### Mocking Examples

**JavaScript (Jest):**
```javascript
// Mock entire module
jest.mock('./emailService');

// Mock specific function
const mockSendEmail = jest.fn();
emailService.sendEmail = mockSendEmail;

// Mock with return value
mockSendEmail.mockResolvedValue({ success: true });

// Verify mock was called
expect(mockSendEmail).toHaveBeenCalledWith('user@example.com', 'Welcome!');
expect(mockSendEmail).toHaveBeenCalledTimes(1);
```

**Python (unittest.mock):**
```python
from unittest.mock import Mock, patch, MagicMock

# Mock object
mock_db = Mock()
mock_db.query.return_value = [{'id': 1}]

# Patch decorator
@patch('module.send_email')
def test_function(mock_email):
    mock_email.return_value = True
    # test code

# Context manager
with patch('module.Database') as mock_db:
    mock_db.return_value.query.return_value = []
    # test code
```

### Test Doubles Types

**Dummy:** Passed but never used
```javascript
const dummyLogger = { log: () => {} };
```

**Stub:** Returns predefined data
```javascript
const stub = {
  getUserById: () => ({ id: 1, name: 'Test' })
};
```

**Spy:** Records how it was called
```javascript
const spy = jest.spyOn(service, 'sendEmail');
expect(spy).toHaveBeenCalled();
```

**Mock:** Expects specific calls
```javascript
const mock = jest.fn();
mock.mockReturnValue(42);
expect(mock()).toBe(42);
```

**Fake:** Working implementation
```javascript
class FakeDatabase {
  constructor() { this.data = []; }
  insert(item) { this.data.push(item); }
  query() { return this.data; }
}
```

## Test Coverage Guidelines

### Coverage Metrics

**Line Coverage:** 80%+ recommended
- Percentage of code lines executed during tests

**Branch Coverage:** 75%+ recommended
- Percentage of decision branches tested

**Function Coverage:** 90%+ recommended
- Percentage of functions called during tests

**Statement Coverage:** 80%+ recommended
- Percentage of statements executed

### Running Coverage Reports

**JavaScript (Jest):**
```bash
npm test -- --coverage

# Coverage threshold in package.json
{
  "jest": {
    "coverageThreshold": {
      "global": {
        "branches": 75,
        "functions": 90,
        "lines": 80,
        "statements": 80
      }
    }
  }
}
```

**Python (pytest + coverage):**
```bash
pytest --cov=src --cov-report=html --cov-report=term

# Coverage config in .coveragerc
[run]
omit = */tests/*

[report]
fail_under = 80
```

**Go:**
```bash
go test -cover ./...
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out
```

### What to Test (Priority Order)

1. **Critical Business Logic** - Core functionality
2. **Public API/Interfaces** - User-facing functions
3. **Error Handling** - Edge cases and failures
4. **Data Validation** - Input/output validation
5. **Security Critical Code** - Authentication, authorization
6. **Complex Algorithms** - Non-trivial logic
7. **Integration Points** - External dependencies

### What NOT to Test

- Third-party libraries (trust they're tested)
- Framework code
- Simple getters/setters
- Configuration files
- Generated code
- Trivial one-line functions

## Test Templates for Common Scenarios

### API Endpoint Testing
```javascript
describe('POST /api/users', () => {
  it('should create user with valid data', async () => {
    const userData = { name: 'John', email: 'john@example.com' };

    const response = await request(app)
      .post('/api/users')
      .send(userData)
      .expect(201);

    expect(response.body).toMatchObject({
      id: expect.any(Number),
      name: 'John',
      email: 'john@example.com'
    });
  });

  it('should return 400 with invalid email', async () => {
    const response = await request(app)
      .post('/api/users')
      .send({ name: 'John', email: 'invalid' })
      .expect(400);

    expect(response.body.error).toContain('Invalid email');
  });

  it('should require authentication', async () => {
    await request(app)
      .post('/api/users')
      .send({ name: 'John' })
      .expect(401);
  });
});
```

### Database Integration Testing
```javascript
describe('UserRepository', () => {
  beforeAll(async () => {
    await database.connect();
  });

  afterAll(async () => {
    await database.disconnect();
  });

  beforeEach(async () => {
    await database.clear('users');
  });

  it('should persist user to database', async () => {
    const user = await repository.create({
      name: 'John',
      email: 'john@example.com'
    });

    const found = await repository.findById(user.id);
    expect(found).toMatchObject({ name: 'John' });
  });
});
```

### Async/Promise Testing
```javascript
// Using async/await (recommended)
test('should fetch user data', async () => {
  const user = await fetchUser(1);
  expect(user.name).toBe('John');
});

// Using .resolves
test('should fetch user data', () => {
  return expect(fetchUser(1)).resolves.toMatchObject({ name: 'John' });
});

// Testing rejections
test('should handle error', async () => {
  await expect(fetchUser(999)).rejects.toThrow('User not found');
});
```

### Component Testing (React)
```javascript
import { render, screen, fireEvent } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import LoginForm from './LoginForm';

describe('LoginForm', () => {
  it('should submit form with valid credentials', async () => {
    const onSubmit = jest.fn();
    render(<LoginForm onSubmit={onSubmit} />);

    await userEvent.type(screen.getByLabelText('Email'), 'test@example.com');
    await userEvent.type(screen.getByLabelText('Password'), 'password123');

    fireEvent.click(screen.getByRole('button', { name: /login/i }));

    expect(onSubmit).toHaveBeenCalledWith({
      email: 'test@example.com',
      password: 'password123'
    });
  });

  it('should display validation errors', async () => {
    render(<LoginForm />);

    fireEvent.click(screen.getByRole('button', { name: /login/i }));

    expect(await screen.findByText('Email is required')).toBeInTheDocument();
  });
});
```

### E2E Testing (Playwright)
```javascript
import { test, expect } from '@playwright/test';

test.describe('User Registration Flow', () => {
  test('should complete registration successfully', async ({ page }) => {
    // Navigate to registration page
    await page.goto('/register');

    // Fill form
    await page.fill('[name="name"]', 'John Doe');
    await page.fill('[name="email"]', 'john@example.com');
    await page.fill('[name="password"]', 'SecurePass123!');

    // Submit
    await page.click('button[type="submit"]');

    // Verify success
    await expect(page.locator('.success-message')).toContainText('Registration successful');
    await expect(page).toHaveURL('/dashboard');
  });

  test('should show validation errors', async ({ page }) => {
    await page.goto('/register');
    await page.click('button[type="submit"]');

    await expect(page.locator('.error')).toContainText('Name is required');
  });
});
```

## Testing Checklist

### Pre-Test Planning
- [ ] Identify critical functionality to test
- [ ] Define test cases (happy path + edge cases)
- [ ] Choose appropriate testing framework
- [ ] Set up test environment
- [ ] Plan mocking strategy

### Unit Test Checklist
- [ ] Test happy path (expected behavior)
- [ ] Test edge cases (boundary values)
- [ ] Test error handling
- [ ] Test input validation
- [ ] Mock external dependencies
- [ ] Use descriptive test names
- [ ] Follow AAA pattern
- [ ] Ensure test isolation
- [ ] Verify assertions are meaningful

### Integration Test Checklist
- [ ] Test component interactions
- [ ] Test database operations
- [ ] Test API endpoints
- [ ] Test authentication/authorization
- [ ] Set up and tear down test data
- [ ] Use test database
- [ ] Clean up after tests

### E2E Test Checklist
- [ ] Test complete user workflows
- [ ] Test critical user journeys
- [ ] Test across browsers
- [ ] Test responsive design
- [ ] Verify error messages
- [ ] Test loading states
- [ ] Check accessibility

### Quality Checklist
- [ ] Tests are readable and maintainable
- [ ] Tests run fast (< 1s for unit tests)
- [ ] No flaky tests
- [ ] Tests document expected behavior
- [ ] Coverage meets targets (80%+)
- [ ] All tests pass in CI/CD
- [ ] Tests are deterministic

## Common Testing Pitfalls

### 1. Testing Implementation Details
```javascript
// Bad: Testing internal state
test('should set isLoading to true', () => {
  component.fetchData();
  expect(component.isLoading).toBe(true);
});

// Good: Testing observable behavior
test('should show loading indicator while fetching', () => {
  component.fetchData();
  expect(screen.getByText('Loading...')).toBeInTheDocument();
});
```

### 2. Fragile Tests
```javascript
// Bad: Breaks with UI changes
expect(wrapper.find('div').at(3).text()).toBe('Hello');

// Good: Semantic queries
expect(screen.getByRole('heading', { name: 'Hello' })).toBeInTheDocument();
```

### 3. Test Interdependence
```javascript
// Bad: Tests depend on execution order
describe('bad tests', () => {
  let user;

  test('creates user', () => {
    user = createUser(); // Side effect
  });

  test('updates user', () => {
    updateUser(user); // Breaks if run alone
  });
});

// Good: Independent tests
describe('good tests', () => {
  test('creates user', () => {
    const user = createUser();
    expect(user).toBeDefined();
  });

  test('updates user', () => {
    const user = createUser(); // Fresh data
    updateUser(user);
    expect(user.updated).toBe(true);
  });
});
```

### 4. Over-Mocking
```javascript
// Bad: Mocking everything (testing nothing)
test('should work', () => {
  const mock = jest.fn().mockReturnValue('result');
  expect(mock()).toBe('result'); // Only testing the mock
});

// Good: Mock external dependencies only
test('should process data', () => {
  mockAPI.getData.mockResolvedValue({ data: [1, 2, 3] });
  const result = await processor.process();
  expect(result.sum).toBe(6); // Testing actual logic
});
```

### 5. Ignoring Async Issues
```javascript
// Bad: Not waiting for async operations
test('should load data', () => {
  loadData();
  expect(data).toBeDefined(); // Runs before loadData completes
});

// Good: Properly handle async
test('should load data', async () => {
  await loadData();
  expect(data).toBeDefined();
});
```

### 6. Large Test Files
```javascript
// Bad: 1000+ line test file
describe('UserService', () => {
  test('test 1', () => { /* 50 lines */ });
  test('test 2', () => { /* 50 lines */ });
  // ... 20 more tests
});

// Good: Split into focused test suites
describe('UserService - Creation', () => { ... });
describe('UserService - Validation', () => { ... });
describe('UserService - Updates', () => { ... });
```

### 7. No Negative Testing
```javascript
// Incomplete: Only happy path
test('should create user', () => {
  const user = createUser({ name: 'John', email: 'john@example.com' });
  expect(user).toBeDefined();
});

// Complete: Test failures too
test('should reject invalid email', () => {
  expect(() => createUser({ name: 'John', email: 'invalid' }))
    .toThrow('Invalid email');
});

test('should require name', () => {
  expect(() => createUser({ email: 'john@example.com' }))
    .toThrow('Name is required');
});
```

## Test-Driven Development (TDD)

### TDD Cycle: Red-Green-Refactor

**1. Red: Write failing test**
```javascript
test('should calculate area of rectangle', () => {
  const rect = new Rectangle(5, 10);
  expect(rect.area()).toBe(50); // Fails: area() doesn't exist
});
```

**2. Green: Write minimal code to pass**
```javascript
class Rectangle {
  constructor(width, height) {
    this.width = width;
    this.height = height;
  }

  area() {
    return this.width * this.height;
  }
}
```

**3. Refactor: Improve code**
```javascript
class Rectangle {
  constructor(width, height) {
    this.validateDimensions(width, height);
    this.width = width;
    this.height = height;
  }

  validateDimensions(width, height) {
    if (width <= 0 || height <= 0) {
      throw new Error('Dimensions must be positive');
    }
  }

  area() {
    return this.width * this.height;
  }
}
```

### TDD Benefits
- Forces you to think about design first
- Creates comprehensive test suite naturally
- Catches bugs early
- Serves as documentation
- Encourages refactoring
- Reduces debugging time

## Integration with Other Skills

### Works With:
- **code-reviewer** - Ensures tests exist for code changes
- **security-scanner** - Generates security test cases
- **documentation-generator** - Creates test documentation
- **git-workflow-helper** - Runs tests before commits
- **performance-optimizer** - Generates performance tests

### Test Generation Process:
1. Analyze code structure and dependencies
2. Identify testable units
3. Generate test scaffolding
4. Create test cases for happy path
5. Add edge cases and error handling tests
6. Include mocking for dependencies
7. Add integration tests for interactions
8. Generate E2E tests for user flows
9. Verify test coverage
10. Provide test documentation

## Resources

### General Testing
- [Test Automation University](https://testautomationu.applitools.com/)
- [Martin Fowler - Testing](https://martinfowler.com/testing/)
- [Google Testing Blog](https://testing.googleblog.com/)

### Framework Documentation
- [Jest Documentation](https://jestjs.io/)
- [Pytest Documentation](https://docs.pytest.org/)
- [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/)
- [Playwright Documentation](https://playwright.dev/)
- [Cypress Documentation](https://docs.cypress.io/)

### Best Practices
- [Testing Best Practices](https://github.com/goldbergyoni/javascript-testing-best-practices)
- [Effective Testing](https://www.effective-testing.com/)
- [Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)

### Books
- "Test Driven Development: By Example" by Kent Beck
- "Growing Object-Oriented Software, Guided by Tests" by Steve Freeman
- "The Art of Unit Testing" by Roy Osherove
- "xUnit Test Patterns" by Gerard Meszaros
