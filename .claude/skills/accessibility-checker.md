# Accessibility Checker Skill

## Purpose
Comprehensive accessibility review of frontend code to ensure compliance with WCAG (Web Content Accessibility Guidelines) standards, making web applications usable by everyone, including people with disabilities.

## When to Use
- Before deploying new features to production
- During code reviews for frontend components
- Setting up accessibility testing in CI/CD
- Auditing existing applications for compliance
- Implementing new UI components
- Fixing accessibility bugs
- Preparing for accessibility certification
- Ensuring legal compliance (ADA, Section 508)

## WCAG Standards Explained

### Level A (Must Have)
**Basic accessibility requirements** - Essential for some users to access content.

**Key Requirements:**
- Text alternatives for non-text content
- Captions for audio content
- Content can be presented in different ways
- Content is distinguishable (color not sole indicator)
- All functionality available from keyboard
- Users have enough time to read content
- No content causes seizures (flashing)
- Users can navigate and find content
- Content is readable and understandable
- Pages appear and operate predictably
- Help users avoid and correct mistakes

**Failure to meet Level A = Content is inaccessible to many users**

### Level AA (Should Have)
**Enhanced accessibility** - Industry standard for most organizations.

**Key Requirements:**
- Captions for live audio
- Audio descriptions for video
- Color contrast ratio of at least 4.5:1
- Text can be resized up to 200%
- Images of text avoided (when possible)
- Multiple ways to find content
- Headings and labels describe purpose
- Keyboard focus visible
- Link purpose clear from text
- Error suggestions provided
- Error prevention for legal/financial transactions

**Level AA = Recommended target for most websites and applications**

### Level AAA (Enhanced)
**Highest accessibility level** - Not required for entire sites.

**Key Requirements:**
- Sign language for audio
- Extended audio descriptions
- Color contrast ratio of at least 7:1
- No time limits
- No interruptions
- Re-authentication doesn't lose data
- Help available
- Context-sensitive help available
- Error prevention for all user input

**Level AAA = Apply to critical sections or high-priority content**

## What This Skill Checks

### 1. Semantic HTML
**Purpose:** Proper HTML structure provides meaning and context

**Good Example:**
```html
<!-- Good: Semantic HTML -->
<header>
  <nav aria-label="Main navigation">
    <ul>
      <li><a href="/">Home</a></li>
      <li><a href="/about">About</a></li>
    </ul>
  </nav>
</header>

<main>
  <article>
    <h1>Article Title</h1>
    <p>Article content...</p>
  </article>
</main>

<aside aria-label="Sidebar">
  <h2>Related Content</h2>
  <ul>...</ul>
</aside>

<footer>
  <p>&copy; 2024 Company Name</p>
</footer>
```

**Bad Example:**
```html
<!-- Bad: Non-semantic divs -->
<div class="header">
  <div class="nav">
    <div class="nav-item">Home</div>
    <div class="nav-item">About</div>
  </div>
</div>

<div class="content">
  <div class="title">Article Title</div>
  <div class="text">Article content...</div>
</div>
```

**What to Check:**
- [ ] Use semantic HTML5 elements (`header`, `nav`, `main`, `article`, `section`, `aside`, `footer`)
- [ ] Proper heading hierarchy (h1-h6, no skipped levels)
- [ ] Lists use `ul`, `ol`, `li` elements
- [ ] Tables use `table`, `thead`, `tbody`, `th`, `td`
- [ ] Forms use `form`, `label`, `input`, `fieldset`, `legend`
- [ ] Buttons use `button` element, not `div` with click handlers

### 2. ARIA Attributes
**Purpose:** Enhance accessibility where HTML semantics aren't sufficient

**Good Examples:**
```html
<!-- Accessible Modal Dialog -->
<div role="dialog"
     aria-labelledby="dialog-title"
     aria-describedby="dialog-description"
     aria-modal="true">
  <h2 id="dialog-title">Confirm Action</h2>
  <p id="dialog-description">Are you sure you want to proceed?</p>
  <button>Confirm</button>
  <button>Cancel</button>
</div>

<!-- Accessible Tab Panel -->
<div role="tablist" aria-label="Product Information">
  <button role="tab"
          aria-selected="true"
          aria-controls="panel-1"
          id="tab-1">
    Description
  </button>
  <button role="tab"
          aria-selected="false"
          aria-controls="panel-2"
          id="tab-2">
    Reviews
  </button>
</div>

<div role="tabpanel"
     id="panel-1"
     aria-labelledby="tab-1">
  Product description content...
</div>

<!-- Loading State -->
<div role="status" aria-live="polite" aria-atomic="true">
  Loading results...
</div>

<!-- Required Form Field -->
<label for="email">
  Email
  <span aria-hidden="true">*</span>
</label>
<input id="email"
       type="email"
       required
       aria-required="true"
       aria-describedby="email-help">
<span id="email-help">We'll never share your email</span>
```

**Bad Examples:**
```html
<!-- Bad: Incorrect ARIA usage -->
<div role="button">Click me</div>
<!-- Should use: <button>Click me</button> -->

<!-- Bad: Redundant ARIA -->
<button role="button">Submit</button>
<!-- role="button" is redundant on <button> -->

<!-- Bad: Missing ARIA labels -->
<div role="dialog">
  <p>Are you sure?</p>
</div>
<!-- Missing aria-labelledby or aria-label -->
```

**ARIA Rules:**
1. **First rule of ARIA:** Don't use ARIA if native HTML works
2. **Don't override native semantics** unless absolutely necessary
3. **All interactive ARIA controls must be keyboard accessible**
4. **Don't use `role="presentation"` or `aria-hidden="true"` on focusable elements**
5. **All ARIA roles require proper keyboard interaction patterns**

**What to Check:**
- [ ] ARIA roles used correctly (`button`, `dialog`, `tablist`, `alert`, etc.)
- [ ] ARIA states updated dynamically (`aria-expanded`, `aria-selected`, `aria-checked`)
- [ ] ARIA properties set appropriately (`aria-label`, `aria-labelledby`, `aria-describedby`)
- [ ] Live regions for dynamic content (`aria-live`, `aria-atomic`, `role="status"`)
- [ ] Hidden content properly marked (`aria-hidden="true"`)
- [ ] Required fields marked with `aria-required="true"`

### 3. Keyboard Navigation
**Purpose:** All functionality must be accessible without a mouse

**JavaScript Example:**
```javascript
// Good: Keyboard-accessible custom dropdown
class AccessibleDropdown {
  constructor(element) {
    this.dropdown = element;
    this.trigger = element.querySelector('[data-dropdown-trigger]');
    this.menu = element.querySelector('[data-dropdown-menu]');
    this.items = Array.from(this.menu.querySelectorAll('[role="menuitem"]'));
    this.isOpen = false;
    this.currentIndex = -1;

    this.init();
  }

  init() {
    // Trigger button accessibility
    this.trigger.setAttribute('aria-haspopup', 'true');
    this.trigger.setAttribute('aria-expanded', 'false');

    // Event listeners
    this.trigger.addEventListener('click', () => this.toggle());
    this.trigger.addEventListener('keydown', (e) => this.handleTriggerKeydown(e));
    this.menu.addEventListener('keydown', (e) => this.handleMenuKeydown(e));

    // Close on outside click
    document.addEventListener('click', (e) => {
      if (!this.dropdown.contains(e.target)) {
        this.close();
      }
    });
  }

  toggle() {
    this.isOpen ? this.close() : this.open();
  }

  open() {
    this.isOpen = true;
    this.menu.hidden = false;
    this.trigger.setAttribute('aria-expanded', 'true');
    this.items[0]?.focus();
    this.currentIndex = 0;
  }

  close() {
    this.isOpen = false;
    this.menu.hidden = true;
    this.trigger.setAttribute('aria-expanded', 'false');
    this.trigger.focus();
    this.currentIndex = -1;
  }

  handleTriggerKeydown(event) {
    switch (event.key) {
      case 'Enter':
      case ' ':
      case 'ArrowDown':
        event.preventDefault();
        this.open();
        break;
      case 'Escape':
        this.close();
        break;
    }
  }

  handleMenuKeydown(event) {
    switch (event.key) {
      case 'ArrowDown':
        event.preventDefault();
        this.focusNext();
        break;
      case 'ArrowUp':
        event.preventDefault();
        this.focusPrevious();
        break;
      case 'Home':
        event.preventDefault();
        this.focusFirst();
        break;
      case 'End':
        event.preventDefault();
        this.focusLast();
        break;
      case 'Escape':
        event.preventDefault();
        this.close();
        break;
      case 'Tab':
        this.close();
        break;
    }
  }

  focusNext() {
    this.currentIndex = (this.currentIndex + 1) % this.items.length;
    this.items[this.currentIndex].focus();
  }

  focusPrevious() {
    this.currentIndex = this.currentIndex <= 0
      ? this.items.length - 1
      : this.currentIndex - 1;
    this.items[this.currentIndex].focus();
  }

  focusFirst() {
    this.currentIndex = 0;
    this.items[0].focus();
  }

  focusLast() {
    this.currentIndex = this.items.length - 1;
    this.items[this.currentIndex].focus();
  }
}

// Usage
document.querySelectorAll('[data-dropdown]').forEach(dropdown => {
  new AccessibleDropdown(dropdown);
});
```

**Bad Example:**
```javascript
// Bad: Not keyboard accessible
const dropdown = document.querySelector('.dropdown');
dropdown.addEventListener('click', () => {
  dropdown.classList.toggle('open');
});
// Missing: keyboard events, focus management, ARIA attributes
```

**What to Check:**
- [ ] All interactive elements reachable via Tab key
- [ ] Logical tab order (matches visual layout)
- [ ] Custom controls handle Enter, Space, Arrow keys, Escape
- [ ] Skip navigation links provided
- [ ] Focus trapped in modals
- [ ] Focus returned to trigger element when closing modals/dropdowns
- [ ] No keyboard traps (users can navigate away)
- [ ] Keyboard shortcuts don't conflict with screen readers

**Standard Keyboard Patterns:**
- **Tab/Shift+Tab:** Navigate between elements
- **Enter/Space:** Activate buttons, links, checkboxes
- **Arrow Keys:** Navigate within components (tabs, menus, radio groups)
- **Escape:** Close modals, dropdowns, cancel operations
- **Home/End:** Jump to first/last item in lists
- **Page Up/Down:** Scroll content areas

### 4. Screen Reader Compatibility
**Purpose:** Content must be perceivable by assistive technologies

**React Example:**
```jsx
// Good: Screen reader accessible form
function AccessibleForm() {
  const [errors, setErrors] = useState({});
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [submitStatus, setSubmitStatus] = useState('');

  const handleSubmit = async (e) => {
    e.preventDefault();
    const formData = new FormData(e.target);
    const newErrors = validateForm(formData);

    if (Object.keys(newErrors).length > 0) {
      setErrors(newErrors);
      // Announce errors to screen reader
      setSubmitStatus('Form contains errors. Please correct them and try again.');
      // Focus first error field
      const firstErrorField = document.querySelector('[aria-invalid="true"]');
      firstErrorField?.focus();
      return;
    }

    setIsSubmitting(true);
    setSubmitStatus('Submitting form...');

    try {
      await submitForm(formData);
      setSubmitStatus('Form submitted successfully!');
    } catch (error) {
      setSubmitStatus('Error submitting form. Please try again.');
    } finally {
      setIsSubmitting(false);
    }
  };

  return (
    <form onSubmit={handleSubmit} noValidate>
      {/* Status announcements */}
      <div
        role="status"
        aria-live="polite"
        aria-atomic="true"
        className="sr-only"
      >
        {submitStatus}
      </div>

      {/* Name field */}
      <div className="form-group">
        <label htmlFor="name">
          Full Name
          <span aria-label="required">*</span>
        </label>
        <input
          id="name"
          name="name"
          type="text"
          required
          aria-required="true"
          aria-invalid={!!errors.name}
          aria-describedby={errors.name ? 'name-error' : 'name-help'}
        />
        <span id="name-help" className="help-text">
          Enter your first and last name
        </span>
        {errors.name && (
          <span id="name-error" role="alert" className="error">
            {errors.name}
          </span>
        )}
      </div>

      {/* Email field */}
      <div className="form-group">
        <label htmlFor="email">
          Email Address
          <span aria-label="required">*</span>
        </label>
        <input
          id="email"
          name="email"
          type="email"
          required
          aria-required="true"
          aria-invalid={!!errors.email}
          aria-describedby={errors.email ? 'email-error' : 'email-help'}
        />
        <span id="email-help" className="help-text">
          We'll never share your email
        </span>
        {errors.email && (
          <span id="email-error" role="alert" className="error">
            {errors.email}
          </span>
        )}
      </div>

      {/* Submit button */}
      <button
        type="submit"
        disabled={isSubmitting}
        aria-busy={isSubmitting}
      >
        {isSubmitting ? 'Submitting...' : 'Submit'}
      </button>
    </form>
  );
}

// Visually hidden but accessible to screen readers
// CSS: .sr-only
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}
```

**What to Check:**
- [ ] All images have descriptive alt text (or alt="" for decorative)
- [ ] Links have descriptive text (avoid "click here")
- [ ] Forms have associated labels
- [ ] Error messages announced to screen readers
- [ ] Loading states announced
- [ ] Dynamic content changes announced (aria-live regions)
- [ ] Icon-only buttons have accessible labels
- [ ] Content order makes sense when linearized
- [ ] Tables have proper headers and scope attributes
- [ ] Skip links allow bypassing repetitive content

### 5. Color Contrast
**Purpose:** Sufficient contrast for users with low vision or color blindness

**CSS Examples:**
```css
/* Good: WCAG AA compliant (4.5:1 for normal text) */
.text-primary {
  color: #333333; /* Dark gray */
  background-color: #FFFFFF; /* White */
  /* Contrast ratio: 12.6:1 ✓ */
}

.button-primary {
  color: #FFFFFF; /* White */
  background-color: #0066CC; /* Blue */
  /* Contrast ratio: 7.0:1 ✓ */
}

.alert-error {
  color: #CC0000; /* Red */
  background-color: #FFFFFF; /* White */
  /* Contrast ratio: 5.5:1 ✓ */
}

/* Good: Large text (18pt+) needs 3:1 ratio */
.hero-title {
  font-size: 48px;
  color: #666666; /* Gray */
  background-color: #FFFFFF; /* White */
  /* Contrast ratio: 5.7:1 ✓ */
}

/* Bad: Insufficient contrast */
.text-gray {
  color: #CCCCCC; /* Light gray */
  background-color: #FFFFFF; /* White */
  /* Contrast ratio: 1.6:1 ✗ Fails WCAG AA */
}

/* Bad: Color as only indicator */
.status-success {
  color: green; /* Only uses color */
}

/* Good: Multiple indicators */
.status-success {
  color: green;
}
.status-success::before {
  content: '✓ ';
}
/* Or add text: "Success: " */
```

**Contrast Requirements:**
- **Normal text:** 4.5:1 (Level AA) or 7:1 (Level AAA)
- **Large text (18pt+ or 14pt+ bold):** 3:1 (Level AA) or 4.5:1 (Level AAA)
- **UI components and graphics:** 3:1 (Level AA)
- **Incidental or logo text:** No requirement

**Tools for Testing:**
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- [Contrast Ratio Calculator](https://contrast-ratio.com/)
- Browser DevTools color picker (shows contrast ratio)

**What to Check:**
- [ ] Text meets minimum contrast ratios
- [ ] Links are distinguishable from surrounding text
- [ ] UI components (buttons, inputs) have sufficient contrast
- [ ] Focus indicators are visible (3:1 contrast)
- [ ] Icons and graphics meet 3:1 contrast
- [ ] Color is not the only way to convey information
- [ ] Works in high contrast mode

### 6. Focus Management
**Purpose:** Users must be able to see where keyboard focus is

**CSS Examples:**
```css
/* Good: Clear focus indicators */
button:focus,
a:focus,
input:focus {
  outline: 3px solid #0066CC;
  outline-offset: 2px;
}

/* Better: Custom focus styles */
.btn:focus-visible {
  outline: 3px solid #0066CC;
  outline-offset: 2px;
  box-shadow: 0 0 0 4px rgba(0, 102, 204, 0.2);
}

/* Good: Focus within for complex components */
.card:focus-within {
  box-shadow: 0 0 0 4px rgba(0, 102, 204, 0.2);
}

/* Skip to main content link */
.skip-link {
  position: absolute;
  top: -40px;
  left: 0;
  background: #0066CC;
  color: white;
  padding: 8px;
  text-decoration: none;
  z-index: 100;
}

.skip-link:focus {
  top: 0;
}

/* Bad: Removing focus outline */
button:focus {
  outline: none; /* ✗ Never do this without replacement */
}

/* Acceptable: Remove outline but add alternative */
button:focus {
  outline: none;
  box-shadow: 0 0 0 3px #0066CC;
}
```

**JavaScript Focus Management:**
```javascript
// Good: Focus management in modal
class AccessibleModal {
  constructor(modal) {
    this.modal = modal;
    this.focusableElements = modal.querySelectorAll(
      'a[href], button, textarea, input, select, [tabindex]:not([tabindex="-1"])'
    );
    this.firstFocusable = this.focusableElements[0];
    this.lastFocusable = this.focusableElements[this.focusableElements.length - 1];
  }

  open() {
    // Store element that opened modal
    this.previousActiveElement = document.activeElement;

    // Show modal
    this.modal.hidden = false;
    this.modal.setAttribute('aria-modal', 'true');

    // Focus first element in modal
    this.firstFocusable.focus();

    // Trap focus
    this.modal.addEventListener('keydown', this.trapFocus.bind(this));
  }

  close() {
    // Hide modal
    this.modal.hidden = true;

    // Return focus to trigger
    this.previousActiveElement?.focus();
  }

  trapFocus(event) {
    if (event.key !== 'Tab') return;

    if (event.shiftKey) {
      // Shift+Tab: moving backwards
      if (document.activeElement === this.firstFocusable) {
        event.preventDefault();
        this.lastFocusable.focus();
      }
    } else {
      // Tab: moving forwards
      if (document.activeElement === this.lastFocusable) {
        event.preventDefault();
        this.firstFocusable.focus();
      }
    }
  }
}
```

**What to Check:**
- [ ] Focus indicator always visible (never `outline: none` without replacement)
- [ ] Focus indicator has sufficient contrast (3:1 minimum)
- [ ] Focus order matches visual layout
- [ ] Focus managed when opening/closing modals
- [ ] Focus managed when showing/hiding content
- [ ] Focus not lost when content updates
- [ ] Skip navigation links present
- [ ] No elements with `tabindex` greater than 0

### 7. Form Accessibility
**Purpose:** Forms must be usable by everyone

**Vue.js Example:**
```vue
<template>
  <form @submit.prevent="handleSubmit" novalidate>
    <!-- Error summary -->
    <div v-if="errors.length > 0"
         role="alert"
         class="error-summary"
         tabindex="-1"
         ref="errorSummary">
      <h2>Please correct the following errors:</h2>
      <ul>
        <li v-for="error in errors" :key="error.field">
          <a :href="`#${error.field}`">{{ error.message }}</a>
        </li>
      </ul>
    </div>

    <!-- Text input -->
    <div class="form-group">
      <label :for="`${id}-name`">
        Full Name
        <abbr title="required" aria-label="required">*</abbr>
      </label>
      <input
        :id="`${id}-name`"
        v-model="formData.name"
        type="text"
        required
        :aria-invalid="hasError('name')"
        :aria-describedby="getAriaDescribedBy('name')"
        @blur="validateField('name')"
      />
      <span :id="`${id}-name-help`" class="help-text">
        Enter your first and last name
      </span>
      <span
        v-if="hasError('name')"
        :id="`${id}-name-error`"
        role="alert"
        class="error-text"
      >
        {{ getError('name') }}
      </span>
    </div>

    <!-- Select dropdown -->
    <div class="form-group">
      <label :for="`${id}-country`">
        Country
        <abbr title="required" aria-label="required">*</abbr>
      </label>
      <select
        :id="`${id}-country`"
        v-model="formData.country"
        required
        :aria-invalid="hasError('country')"
        :aria-describedby="getAriaDescribedBy('country')"
      >
        <option value="">Select a country</option>
        <option value="us">United States</option>
        <option value="ca">Canada</option>
        <option value="uk">United Kingdom</option>
      </select>
      <span
        v-if="hasError('country')"
        :id="`${id}-country-error`"
        role="alert"
        class="error-text"
      >
        {{ getError('country') }}
      </span>
    </div>

    <!-- Radio group -->
    <fieldset>
      <legend>
        Subscription Type
        <abbr title="required" aria-label="required">*</abbr>
      </legend>
      <div
        role="radiogroup"
        :aria-describedby="hasError('subscription') ? `${id}-subscription-error` : null"
        :aria-invalid="hasError('subscription')"
      >
        <div class="radio-option">
          <input
            :id="`${id}-subscription-free`"
            v-model="formData.subscription"
            type="radio"
            value="free"
            :name="`${id}-subscription`"
          />
          <label :for="`${id}-subscription-free`">
            Free (Limited features)
          </label>
        </div>
        <div class="radio-option">
          <input
            :id="`${id}-subscription-pro`"
            v-model="formData.subscription"
            type="radio"
            value="pro"
            :name="`${id}-subscription`"
          />
          <label :for="`${id}-subscription-pro`">
            Pro ($9.99/month)
          </label>
        </div>
      </div>
      <span
        v-if="hasError('subscription')"
        :id="`${id}-subscription-error`"
        role="alert"
        class="error-text"
      >
        {{ getError('subscription') }}
      </span>
    </fieldset>

    <!-- Checkbox -->
    <div class="form-group">
      <input
        :id="`${id}-terms`"
        v-model="formData.agreedToTerms"
        type="checkbox"
        required
        :aria-invalid="hasError('agreedToTerms')"
        :aria-describedby="getAriaDescribedBy('agreedToTerms')"
      />
      <label :for="`${id}-terms`">
        I agree to the <a href="/terms">Terms of Service</a>
        <abbr title="required" aria-label="required">*</abbr>
      </label>
      <span
        v-if="hasError('agreedToTerms')"
        :id="`${id}-terms-error`"
        role="alert"
        class="error-text"
      >
        {{ getError('agreedToTerms') }}
      </span>
    </div>

    <!-- Submit -->
    <button type="submit" :disabled="isSubmitting" :aria-busy="isSubmitting">
      {{ isSubmitting ? 'Submitting...' : 'Submit' }}
    </button>

    <!-- Screen reader status -->
    <div role="status" aria-live="polite" aria-atomic="true" class="sr-only">
      {{ statusMessage }}
    </div>
  </form>
</template>

<script>
export default {
  data() {
    return {
      id: `form-${Math.random().toString(36).substr(2, 9)}`,
      formData: {
        name: '',
        country: '',
        subscription: '',
        agreedToTerms: false
      },
      errors: [],
      isSubmitting: false,
      statusMessage: ''
    };
  },
  methods: {
    hasError(field) {
      return this.errors.some(e => e.field === field);
    },
    getError(field) {
      const error = this.errors.find(e => e.field === field);
      return error?.message || '';
    },
    getAriaDescribedBy(field) {
      const ids = [`${this.id}-${field}-help`];
      if (this.hasError(field)) {
        ids.push(`${this.id}-${field}-error`);
      }
      return ids.join(' ');
    },
    validateField(field) {
      // Validation logic...
    },
    async handleSubmit() {
      this.errors = [];
      this.statusMessage = '';

      // Validate
      const validationErrors = this.validateForm();
      if (validationErrors.length > 0) {
        this.errors = validationErrors;
        this.statusMessage = `Form has ${validationErrors.length} error(s). Please review and correct.`;

        // Focus error summary
        this.$nextTick(() => {
          this.$refs.errorSummary?.focus();
        });
        return;
      }

      this.isSubmitting = true;
      this.statusMessage = 'Submitting form...';

      try {
        await this.submitForm();
        this.statusMessage = 'Form submitted successfully!';
      } catch (error) {
        this.statusMessage = 'Error submitting form. Please try again.';
      } finally {
        this.isSubmitting = false;
      }
    }
  }
};
</script>
```

**What to Check:**
- [ ] All inputs have associated labels
- [ ] Labels use `for` attribute matching input `id`
- [ ] Required fields marked with `required` and `aria-required="true"`
- [ ] Error messages linked with `aria-describedby`
- [ ] Errors announced to screen readers (`role="alert"` or `aria-live="assertive"`)
- [ ] Invalid fields marked with `aria-invalid="true"`
- [ ] Field groups use `fieldset` and `legend`
- [ ] Help text linked with `aria-describedby`
- [ ] Error summary provided at top of form
- [ ] Autocomplete attributes used where appropriate
- [ ] Input types match data (email, tel, url, number, date, etc.)

### 8. Alt Text for Images
**Purpose:** Describe images for users who can't see them

**Good Examples:**
```html
<!-- Informative images -->
<img src="chart.png" alt="Bar chart showing 50% increase in sales from Q1 to Q2 2024">

<img src="warning.png" alt="Warning: This action cannot be undone">

<!-- Functional images (buttons, links) -->
<a href="/search">
  <img src="search-icon.png" alt="Search">
</a>

<button>
  <img src="trash-icon.png" alt="Delete item">
</button>

<!-- Decorative images -->
<img src="decorative-border.png" alt="" role="presentation">

<!-- Complex images with extended description -->
<figure>
  <img src="complex-diagram.png"
       alt="System architecture diagram"
       aria-describedby="diagram-description">
  <figcaption id="diagram-description">
    The diagram shows three layers: Client layer with mobile and web apps,
    API Gateway in the middle, and Backend layer with authentication,
    database, and storage services.
  </figcaption>
</figure>

<!-- CSS background images that convey meaning -->
<div role="img"
     aria-label="Team photo from company retreat 2024"
     style="background-image: url('team-photo.jpg')">
</div>

<!-- SVG images -->
<svg role="img" aria-labelledby="logo-title">
  <title id="logo-title">Company Logo</title>
  <!-- SVG content -->
</svg>
```

**Bad Examples:**
```html
<!-- Bad: Missing alt -->
<img src="important-chart.png">

<!-- Bad: Redundant or useless alt -->
<img src="photo.jpg" alt="image">
<img src="logo.png" alt="logo.png">

<!-- Bad: Alt text too long -->
<img src="photo.jpg" alt="This is a photograph taken on a sunny day in
     July 2024 at the park showing three people sitting on a bench...">
<!-- Use aria-describedby for long descriptions -->

<!-- Bad: Decorative image with alt text -->
<img src="decorative-line.png" alt="decorative line">
<!-- Should be: alt="" -->
```

**Alt Text Guidelines:**
- **Be concise:** Usually less than 100 characters
- **Be specific:** Describe what's important about the image
- **Don't include "image of" or "picture of"** - Screen readers announce it's an image
- **For decorative images:** Use `alt=""` (empty string, not omitted)
- **For complex images:** Use short alt + longer description via `aria-describedby`
- **For functional images:** Describe the action, not the image
- **Context matters:** Same image may need different alt text in different contexts

**What to Check:**
- [ ] All `<img>` elements have `alt` attribute
- [ ] Alt text is meaningful and descriptive
- [ ] Decorative images have `alt=""`
- [ ] Functional images describe the action
- [ ] Complex images have extended descriptions
- [ ] CSS background images with meaning have text alternatives
- [ ] SVG images have `<title>` or `aria-label`
- [ ] Icon fonts have text alternatives or `aria-hidden="true"`

### 9. Video Captions and Audio Descriptions
**Purpose:** Make multimedia accessible to deaf and blind users

**HTML5 Video with Captions:**
```html
<!-- Good: Video with captions and descriptions -->
<video controls>
  <source src="video.mp4" type="video/mp4">
  <track kind="captions"
         src="captions-en.vtt"
         srclang="en"
         label="English"
         default>
  <track kind="captions"
         src="captions-es.vtt"
         srclang="es"
         label="Español">
  <track kind="descriptions"
         src="descriptions-en.vtt"
         srclang="en"
         label="English descriptions">
  <track kind="subtitles"
         src="subtitles-en.vtt"
         srclang="en"
         label="English subtitles">
  Your browser doesn't support HTML5 video.
</video>

<!-- Audio with transcript -->
<audio controls>
  <source src="podcast.mp3" type="audio/mpeg">
  Your browser doesn't support HTML5 audio.
</audio>
<div>
  <h3>Transcript</h3>
  <button aria-expanded="false"
          aria-controls="transcript-content"
          onclick="toggleTranscript()">
    Show Transcript
  </button>
  <div id="transcript-content" hidden>
    <p>[Full transcript of audio content...]</p>
  </div>
</div>
```

**WebVTT Caption File Example (captions-en.vtt):**
```
WEBVTT

00:00:00.000 --> 00:00:03.000
Welcome to our accessibility tutorial.

00:00:03.500 --> 00:00:07.000
Today we'll learn about making videos accessible.

00:00:07.500 --> 00:00:12.000
Captions are essential for deaf and hard of hearing users.
```

**React Video Player Example:**
```jsx
import React, { useRef, useState } from 'react';

function AccessibleVideoPlayer({ videoSrc, captionsSrc, posterSrc }) {
  const videoRef = useRef(null);
  const [isPlaying, setIsPlaying] = useState(false);
  const [currentTime, setCurrentTime] = useState(0);
  const [duration, setDuration] = useState(0);

  const togglePlay = () => {
    if (videoRef.current.paused) {
      videoRef.current.play();
      setIsPlaying(true);
    } else {
      videoRef.current.pause();
      setIsPlaying(false);
    }
  };

  const handleTimeUpdate = () => {
    setCurrentTime(videoRef.current.currentTime);
  };

  const handleLoadedMetadata = () => {
    setDuration(videoRef.current.duration);
  };

  const handleSeek = (e) => {
    const seekTime = parseFloat(e.target.value);
    videoRef.current.currentTime = seekTime;
    setCurrentTime(seekTime);
  };

  const formatTime = (seconds) => {
    const mins = Math.floor(seconds / 60);
    const secs = Math.floor(seconds % 60);
    return `${mins}:${secs.toString().padStart(2, '0')}`;
  };

  return (
    <div className="video-player">
      <video
        ref={videoRef}
        poster={posterSrc}
        onTimeUpdate={handleTimeUpdate}
        onLoadedMetadata={handleLoadedMetadata}
        aria-label="Video player"
      >
        <source src={videoSrc} type="video/mp4" />
        <track
          kind="captions"
          src={captionsSrc}
          srcLang="en"
          label="English"
          default
        />
      </video>

      {/* Custom controls */}
      <div className="controls" role="group" aria-label="Video controls">
        <button
          onClick={togglePlay}
          aria-label={isPlaying ? 'Pause' : 'Play'}
        >
          {isPlaying ? 'Pause' : 'Play'}
        </button>

        <div className="time-display" aria-live="off">
          <span aria-label={`Current time ${formatTime(currentTime)}`}>
            {formatTime(currentTime)}
          </span>
          {' / '}
          <span aria-label={`Duration ${formatTime(duration)}`}>
            {formatTime(duration)}
          </span>
        </div>

        <label htmlFor="seek-slider" className="sr-only">
          Seek video
        </label>
        <input
          id="seek-slider"
          type="range"
          min="0"
          max={duration}
          value={currentTime}
          onChange={handleSeek}
          aria-valuemin={0}
          aria-valuemax={duration}
          aria-valuenow={currentTime}
          aria-valuetext={`${formatTime(currentTime)} of ${formatTime(duration)}`}
        />
      </div>
    </div>
  );
}
```

**What to Check:**
- [ ] All videos have captions (closed captions preferred)
- [ ] Captions are accurate and synchronized
- [ ] Captions include sound effects and speaker identification
- [ ] Audio descriptions provided for important visual content
- [ ] Transcript provided for audio-only content
- [ ] Video player controls are keyboard accessible
- [ ] Video doesn't autoplay with sound
- [ ] Media can be paused
- [ ] Volume controls available

**Caption Requirements:**
- **Accuracy:** Captions match spoken words
- **Synchronization:** Appear at same time as audio
- **Completeness:** Include all spoken words and relevant sounds
- **Placement:** Don't obscure important visual content
- **Speaker identification:** Indicate who is speaking
- **Sound effects:** Include [music], [laughter], [door slam], etc.

### 10. Document Structure
**Purpose:** Proper structure helps navigation and understanding

**Good Example:**
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Accessible Page Title - Site Name</title>

  <!-- Skip to main content link -->
  <style>
    .skip-link {
      position: absolute;
      top: -40px;
      left: 0;
      background: #000;
      color: white;
      padding: 8px;
      z-index: 100;
    }
    .skip-link:focus {
      top: 0;
    }
  </style>
</head>
<body>
  <!-- Skip navigation -->
  <a href="#main-content" class="skip-link">Skip to main content</a>

  <!-- Page header -->
  <header role="banner">
    <div class="logo">
      <img src="logo.png" alt="Company Name">
    </div>

    <!-- Main navigation -->
    <nav role="navigation" aria-label="Main navigation">
      <ul>
        <li><a href="/" aria-current="page">Home</a></li>
        <li><a href="/about">About</a></li>
        <li><a href="/services">Services</a></li>
        <li><a href="/contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <!-- Main content -->
  <main id="main-content" role="main">
    <!-- Page title -->
    <h1>Page Title</h1>

    <!-- Content section -->
    <article>
      <h2>Section Heading</h2>
      <p>Content goes here...</p>

      <section>
        <h3>Subsection Heading</h3>
        <p>More content...</p>
      </section>

      <section>
        <h3>Another Subsection</h3>
        <p>Additional content...</p>
      </section>
    </article>

    <!-- Sidebar -->
    <aside role="complementary" aria-label="Related content">
      <h2>Related Links</h2>
      <ul>
        <li><a href="/related-1">Related Article 1</a></li>
        <li><a href="/related-2">Related Article 2</a></li>
      </ul>
    </aside>
  </main>

  <!-- Page footer -->
  <footer role="contentinfo">
    <nav aria-label="Footer navigation">
      <ul>
        <li><a href="/privacy">Privacy Policy</a></li>
        <li><a href="/terms">Terms of Service</a></li>
        <li><a href="/accessibility">Accessibility</a></li>
      </ul>
    </nav>
    <p>&copy; 2024 Company Name. All rights reserved.</p>
  </footer>
</body>
</html>
```

**Heading Structure:**
```html
<!-- Good: Logical heading hierarchy -->
<h1>Main Page Title</h1>
  <h2>Section 1</h2>
    <h3>Subsection 1.1</h3>
    <h3>Subsection 1.2</h3>
  <h2>Section 2</h2>
    <h3>Subsection 2.1</h3>

<!-- Bad: Skipped heading levels -->
<h1>Main Page Title</h1>
  <h4>Section 1</h4> <!-- Skipped h2 and h3 -->
```

**Landmark Regions:**
```html
<!-- Explicit landmarks -->
<header role="banner">...</header>
<nav role="navigation" aria-label="Main">...</nav>
<main role="main">...</main>
<aside role="complementary">...</aside>
<footer role="contentinfo">...</footer>
<form role="search" aria-label="Site">...</form>

<!-- Multiple landmarks of same type need labels -->
<nav aria-label="Main navigation">...</nav>
<nav aria-label="Footer navigation">...</nav>
```

**What to Check:**
- [ ] Page has a descriptive `<title>`
- [ ] HTML lang attribute set correctly
- [ ] One `<h1>` per page
- [ ] Headings form logical hierarchy (no skipped levels)
- [ ] Landmark regions used (`header`, `nav`, `main`, `aside`, `footer`)
- [ ] Multiple landmarks of same type have unique labels
- [ ] Skip navigation link present
- [ ] Current page indicated in navigation (`aria-current="page"`)
- [ ] Lists use proper list markup (`ul`, `ol`, `dl`)
- [ ] Tables have `<caption>` or `aria-label`
- [ ] Table headers use `<th>` with `scope` attribute

## Tools and Testing

### Automated Testing Tools

#### 1. axe-core
**Most popular accessibility testing library**

**Installation (npm):**
```bash
npm install --save-dev @axe-core/cli
```

**Usage:**
```bash
# Test a URL
npx axe https://example.com

# Test a local file
npx axe index.html

# Output to JSON
npx axe https://example.com --save results.json
```

**Integration with Jest:**
```javascript
// Install: npm install --save-dev jest-axe
import { axe, toHaveNoViolations } from 'jest-axe';

expect.extend(toHaveNoViolations);

test('page should have no accessibility violations', async () => {
  const html = `
    <html lang="en">
      <body>
        <button>Click me</button>
      </body>
    </html>
  `;

  const results = await axe(html);
  expect(results).toHaveNoViolations();
});
```

**Integration with Playwright:**
```javascript
// Install: npm install --save-dev @axe-core/playwright
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test('should not have accessibility violations', async ({ page }) => {
  await page.goto('https://example.com');

  const accessibilityScanResults = await new AxeBuilder({ page }).analyze();

  expect(accessibilityScanResults.violations).toEqual([]);
});
```

**Integration with Cypress:**
```javascript
// Install: npm install --save-dev cypress-axe
import 'cypress-axe';

describe('Accessibility tests', () => {
  beforeEach(() => {
    cy.visit('/');
    cy.injectAxe();
  });

  it('Has no detectable accessibility violations', () => {
    cy.checkA11y();
  });

  it('Has no accessibility violations on specific element', () => {
    cy.checkA11y('.main-content');
  });
});
```

#### 2. Lighthouse
**Google's automated testing tool**

**Installation:**
```bash
npm install -g lighthouse
```

**Usage:**
```bash
# Run Lighthouse audit
lighthouse https://example.com --only-categories=accessibility

# Output to HTML
lighthouse https://example.com --only-categories=accessibility --output html --output-path ./report.html

# Headless mode
lighthouse https://example.com --only-categories=accessibility --chrome-flags="--headless"
```

**Lighthouse CI for CI/CD:**
```yaml
# .github/workflows/lighthouse.yml
name: Lighthouse CI
on: [push]

jobs:
  lighthouse:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm install
      - run: npm run build
      - run: npm install -g @lhci/cli
      - run: lhci autorun
```

**lighthouserc.json:**
```json
{
  "ci": {
    "collect": {
      "staticDistDir": "./dist",
      "url": ["/", "/about", "/contact"]
    },
    "assert": {
      "assertions": {
        "categories:accessibility": ["error", { "minScore": 0.9 }]
      }
    }
  }
}
```

#### 3. WAVE (WebAIM)
**Web Accessibility Evaluation Tool**

- **Browser Extension:** [Chrome](https://chrome.google.com/webstore/detail/wave-evaluation-tool/jbbplnpkjmmeebjpijfedlgcdilocofh), [Firefox](https://addons.mozilla.org/en-US/firefox/addon/wave-accessibility-tool/)
- **API:** [WAVE API](https://wave.webaim.org/api/)
- **Features:**
  - Visual feedback directly on page
  - Color contrast checker
  - Structural elements visualization
  - Error, alert, and feature icons

**WAVE API Usage:**
```javascript
// Using WAVE API
const WAVE_API_KEY = 'your-api-key';
const url = 'https://example.com';

const response = await fetch(
  `https://wave.webaim.org/api/request?key=${WAVE_API_KEY}&url=${url}&reporttype=4`
);

const results = await response.json();
console.log('Errors:', results.categories.error.count);
console.log('Alerts:', results.categories.alert.count);
```

#### 4. pa11y
**Automated accessibility testing**

**Installation:**
```bash
npm install -g pa11y
```

**Usage:**
```bash
# Test a URL
pa11y https://example.com

# Test with specific standard
pa11y --standard WCAG2AA https://example.com

# Output as JSON
pa11y --reporter json https://example.com

# Test multiple pages
pa11y --sitemap https://example.com/sitemap.xml
```

**pa11y-ci for CI/CD:**
```json
// .pa11yci
{
  "defaults": {
    "standard": "WCAG2AA",
    "timeout": 10000
  },
  "urls": [
    "https://example.com/",
    "https://example.com/about",
    "https://example.com/contact"
  ]
}
```

**GitHub Actions:**
```yaml
# .github/workflows/accessibility.yml
name: Accessibility Tests
on: [push, pull_request]

jobs:
  pa11y:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm install -g pa11y-ci
      - run: pa11y-ci
```

### Screen Reader Testing

#### Popular Screen Readers

**NVDA (Windows - Free)**
- Download: [nvaccess.org](https://www.nvaccess.org/)
- Most popular free screen reader
- Good for testing web applications

**JAWS (Windows - Paid)**
- Industry standard for Windows
- Most comprehensive features
- Free 40-minute demo mode

**VoiceOver (macOS/iOS - Built-in)**
- Enable: System Preferences > Accessibility > VoiceOver
- Keyboard shortcut: Cmd+F5
- Good for testing Apple ecosystem

**TalkBack (Android - Built-in)**
- Enable: Settings > Accessibility > TalkBack
- Good for mobile testing

**Narrator (Windows - Built-in)**
- Enable: Windows+Ctrl+Enter
- Basic testing

#### Basic Screen Reader Commands

**NVDA (Windows):**
```
Ctrl               - Stop reading
Insert+Down Arrow  - Read from current position
Insert+Space       - Switch to browse/focus mode
H                  - Next heading
K                  - Next link
F                  - Next form field
B                  - Next button
E                  - Next edit field
T                  - Next table
```

**VoiceOver (macOS):**
```
VO = Ctrl+Option

VO+A               - Start reading
Ctrl                - Stop reading
VO+Right Arrow     - Next item
VO+Left Arrow      - Previous item
VO+U               - Open rotor (navigation menu)
VO+Cmd+H           - Next heading
VO+Space           - Activate element
```

**Testing Checklist with Screen Reader:**
- [ ] All content is announced
- [ ] Announcement order is logical
- [ ] Interactive elements are identified correctly
- [ ] Form labels are announced with inputs
- [ ] Errors are announced
- [ ] Dynamic content changes are announced
- [ ] Images have meaningful alternatives
- [ ] Links are descriptive out of context
- [ ] Keyboard navigation works smoothly
- [ ] Focus is managed properly

### Manual Testing

#### Keyboard-Only Testing
**Test without mouse:**
```
1. Unplug mouse or disable touchpad
2. Tab through entire page
3. Verify you can reach all interactive elements
4. Test all functionality with keyboard only
5. Verify focus is always visible
6. Check logical tab order
```

**Checklist:**
- [ ] Can navigate to all interactive elements
- [ ] Tab order is logical
- [ ] Focus indicator always visible
- [ ] Can activate buttons with Enter/Space
- [ ] Can close modals with Escape
- [ ] Can navigate menus with arrow keys
- [ ] No keyboard traps
- [ ] Skip navigation works

#### Color Contrast Testing
**Tools:**
- Browser DevTools color picker
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- [Contrast Ratio Calculator](https://contrast-ratio.com/)

**Process:**
1. Check all text against backgrounds
2. Check UI components (buttons, inputs)
3. Check focus indicators
4. Check hover/active states
5. Verify icons and graphics

#### Zoom Testing
**Test at different zoom levels:**
```
1. Browser zoom to 200%
2. Verify all content is still readable
3. Verify no horizontal scrolling (for text)
4. Check layout doesn't break
5. Test at 400% for single-column view
```

#### Color Blindness Testing
**Tools:**
- [Coblis — Color Blindness Simulator](https://www.color-blindness.com/coblis-color-blindness-simulator/)
- [Chrome Lens Extension](https://chrome.google.com/webstore/detail/colorblindly/floniaahmccleoclneebhhmnjgdfijgg)

**Test for:**
- Protanopia (red-blind)
- Deuteranopia (green-blind)
- Tritanopia (blue-blind)
- Monochromacy (complete color blindness)

## Common Accessibility Issues and Fixes

### Issue 1: Images Without Alt Text
**Problem:**
```html
<img src="chart.png">
```

**Fix:**
```html
<img src="chart.png" alt="Bar chart showing 50% increase in sales from Q1 to Q2 2024">
```

### Issue 2: Poor Link Text
**Problem:**
```html
<a href="/report.pdf">Click here</a> to download the report.
```

**Fix:**
```html
<a href="/report.pdf">Download the Q2 2024 sales report (PDF, 2MB)</a>
```

### Issue 3: Missing Form Labels
**Problem:**
```html
<input type="text" placeholder="Enter your name">
```

**Fix:**
```html
<label for="name">Name</label>
<input id="name" type="text" placeholder="Enter your name">
```

### Issue 4: Insufficient Color Contrast
**Problem:**
```css
.text {
  color: #999;
  background: #fff;
  /* Contrast ratio: 2.8:1 - Fails WCAG AA */
}
```

**Fix:**
```css
.text {
  color: #595959;
  background: #fff;
  /* Contrast ratio: 7.0:1 - Passes WCAG AAA */
}
```

### Issue 5: Non-Keyboard-Accessible Dropdown
**Problem:**
```javascript
// Only responds to clicks
dropdown.addEventListener('click', () => {
  dropdown.classList.toggle('open');
});
```

**Fix:**
```javascript
// Handles keyboard events
dropdown.addEventListener('click', toggleDropdown);
dropdown.addEventListener('keydown', (e) => {
  if (e.key === 'Enter' || e.key === ' ') {
    e.preventDefault();
    toggleDropdown();
  }
  if (e.key === 'Escape' && isOpen) {
    closeDropdown();
  }
});
```

### Issue 6: Removing Focus Outline
**Problem:**
```css
button:focus {
  outline: none; /* Never do this without replacement! */
}
```

**Fix:**
```css
button:focus-visible {
  outline: 3px solid #0066CC;
  outline-offset: 2px;
}
```

### Issue 7: Inaccessible Modal
**Problem:**
```javascript
// Basic modal with no accessibility
function showModal() {
  modal.style.display = 'block';
}
```

**Fix:**
```javascript
function showModal() {
  // Store previous focus
  previousFocus = document.activeElement;

  // Show modal
  modal.style.display = 'block';
  modal.setAttribute('aria-modal', 'true');
  modal.setAttribute('role', 'dialog');

  // Focus first element
  const firstFocusable = modal.querySelector('button, input, select, textarea');
  firstFocusable?.focus();

  // Trap focus
  modal.addEventListener('keydown', trapFocus);

  // Add overlay to prevent interaction with background
  document.body.style.overflow = 'hidden';
}

function closeModal() {
  modal.style.display = 'none';
  modal.removeAttribute('aria-modal');
  document.body.style.overflow = '';

  // Return focus
  previousFocus?.focus();
}
```

### Issue 8: Unlabeled Icon Buttons
**Problem:**
```html
<button>
  <i class="icon-trash"></i>
</button>
```

**Fix:**
```html
<button aria-label="Delete item">
  <i class="icon-trash" aria-hidden="true"></i>
</button>
```

### Issue 9: Tables Without Headers
**Problem:**
```html
<table>
  <tr>
    <td>Name</td>
    <td>Email</td>
  </tr>
  <tr>
    <td>John</td>
    <td>john@example.com</td>
  </tr>
</table>
```

**Fix:**
```html
<table>
  <caption>User List</caption>
  <thead>
    <tr>
      <th scope="col">Name</th>
      <th scope="col">Email</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>John</td>
      <td>john@example.com</td>
    </tr>
  </tbody>
</table>
```

### Issue 10: Auto-Playing Media
**Problem:**
```html
<video src="video.mp4" autoplay></video>
```

**Fix:**
```html
<video src="video.mp4" controls>
  <track kind="captions" src="captions.vtt" srclang="en" label="English" default>
</video>
<!-- Let users choose to play -->
```

## Framework-Specific Guidance

### React

**Accessible React Component:**
```jsx
import React, { useState, useRef, useEffect } from 'react';

function AccessibleTooltip({ children, content }) {
  const [isVisible, setIsVisible] = useState(false);
  const tooltipId = useRef(`tooltip-${Math.random().toString(36).substr(2, 9)}`);

  return (
    <span className="tooltip-wrapper">
      <button
        aria-describedby={isVisible ? tooltipId.current : undefined}
        onMouseEnter={() => setIsVisible(true)}
        onMouseLeave={() => setIsVisible(false)}
        onFocus={() => setIsVisible(true)}
        onBlur={() => setIsVisible(false)}
      >
        {children}
      </button>
      {isVisible && (
        <span
          id={tooltipId.current}
          role="tooltip"
          className="tooltip-content"
        >
          {content}
        </span>
      )}
    </span>
  );
}

// Usage
<AccessibleTooltip content="Additional information">
  Hover or focus me
</AccessibleTooltip>
```

**React Accessibility Libraries:**
- **@reach/ui** - Accessible UI components
- **react-aria** - Adobe's accessible React hooks
- **reakit** - Accessible React components
- **chakra-ui** - Accessible component library
- **Radix UI** - Unstyled accessible components

**React-Specific Tips:**
- Use semantic HTML elements
- Set `htmlFor` on labels (not `for`)
- Use fragments to avoid extra divs
- Manage focus in useEffect
- Use refs for focus management
- Test with react-axe in development

### Vue.js

**Accessible Vue Component:**
```vue
<template>
  <div class="accordion">
    <h2>
      <button
        :id="`accordion-${id}-trigger`"
        :aria-expanded="isOpen.toString()"
        :aria-controls="`accordion-${id}-panel`"
        @click="toggle"
      >
        <span>{{ title }}</span>
        <span aria-hidden="true">{{ isOpen ? '−' : '+' }}</span>
      </button>
    </h2>
    <div
      :id="`accordion-${id}-panel`"
      :aria-labelledby="`accordion-${id}-trigger`"
      :hidden="!isOpen"
      role="region"
    >
      <slot></slot>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    title: {
      type: String,
      required: true
    },
    defaultOpen: {
      type: Boolean,
      default: false
    }
  },
  data() {
    return {
      id: Math.random().toString(36).substr(2, 9),
      isOpen: this.defaultOpen
    };
  },
  methods: {
    toggle() {
      this.isOpen = !this.isOpen;
    }
  }
};
</script>

<!-- Usage -->
<accessible-accordion title="Section 1">
  <p>Content goes here</p>
</accessible-accordion>
```

**Vue Accessibility Libraries:**
- **vue-a11y-utils** - Accessibility utilities for Vue
- **vue-announcer** - Screen reader announcements
- **vue-focus-lock** - Focus management
- **vue-axe** - Accessibility testing in development

**Vue-Specific Tips:**
- Use `v-bind` for dynamic ARIA attributes
- Manage focus with refs
- Use `v-show` vs `v-if` carefully (hidden vs removed from DOM)
- Announce route changes for SPAs
- Test with vue-axe plugin

### Angular

**Accessible Angular Component:**
```typescript
// accessible-tabs.component.ts
import { Component, Input, QueryList, ContentChildren, AfterContentInit } from '@angular/core';

@Component({
  selector: 'app-tab',
  template: `
    <div [hidden]="!active"
         role="tabpanel"
         [id]="id"
         [attr.aria-labelledby]="'tab-' + id">
      <ng-content></ng-content>
    </div>
  `
})
export class TabComponent {
  @Input() title: string;
  @Input() active = false;
  id = `panel-${Math.random().toString(36).substr(2, 9)}`;
}

@Component({
  selector: 'app-tabs',
  template: `
    <div class="tabs">
      <div role="tablist" [attr.aria-label]="ariaLabel">
        <button
          *ngFor="let tab of tabs; let i = index"
          role="tab"
          [id]="'tab-' + tab.id"
          [attr.aria-selected]="tab.active"
          [attr.aria-controls]="tab.id"
          [tabindex]="tab.active ? 0 : -1"
          (click)="selectTab(tab)"
          (keydown)="onKeyDown($event, i)"
        >
          {{ tab.title }}
        </button>
      </div>
      <ng-content></ng-content>
    </div>
  `
})
export class TabsComponent implements AfterContentInit {
  @Input() ariaLabel: string = 'Tabs';
  @ContentChildren(TabComponent) tabs: QueryList<TabComponent>;

  ngAfterContentInit() {
    const activeTabs = this.tabs.filter(tab => tab.active);
    if (activeTabs.length === 0 && this.tabs.length > 0) {
      this.selectTab(this.tabs.first);
    }
  }

  selectTab(selectedTab: TabComponent) {
    this.tabs.forEach(tab => tab.active = false);
    selectedTab.active = true;
  }

  onKeyDown(event: KeyboardEvent, index: number) {
    const tabArray = this.tabs.toArray();

    switch (event.key) {
      case 'ArrowRight':
        event.preventDefault();
        this.selectTab(tabArray[(index + 1) % tabArray.length]);
        break;
      case 'ArrowLeft':
        event.preventDefault();
        const prevIndex = index === 0 ? tabArray.length - 1 : index - 1;
        this.selectTab(tabArray[prevIndex]);
        break;
      case 'Home':
        event.preventDefault();
        this.selectTab(tabArray[0]);
        break;
      case 'End':
        event.preventDefault();
        this.selectTab(tabArray[tabArray.length - 1]);
        break;
    }
  }
}

// Usage
<app-tabs ariaLabel="Product Information">
  <app-tab title="Description" [active]="true">
    <p>Product description...</p>
  </app-tab>
  <app-tab title="Reviews">
    <p>Customer reviews...</p>
  </app-tab>
</app-tabs>
```

**Angular Accessibility Libraries:**
- **@angular/cdk/a11y** - CDK accessibility utilities
- **@angular-material** - Accessible components
- **ngx-a11y** - Accessibility helpers

**Angular-Specific Tips:**
- Use Angular CDK for focus management
- Leverage built-in ARIA support
- Test with angular-axe
- Use LiveAnnouncer for dynamic content
- Properly handle dynamic content with ViewChild

## Automated vs Manual Testing

### Automated Testing (30-40% of issues)

**What Automated Tools Catch:**
- Missing alt text
- Missing form labels
- Insufficient color contrast
- Missing ARIA attributes
- Invalid HTML
- Missing page title
- Missing lang attribute
- Duplicate IDs
- Empty links/buttons

**Limitations:**
- Can't test keyboard navigation flow
- Can't verify focus management
- Can't assess meaningful alt text quality
- Can't test screen reader experience
- Can't evaluate logical reading order
- Can't test dynamic content changes
- Can't assess context-specific accessibility

### Manual Testing (60-70% of issues)

**What Manual Testing Catches:**
- Keyboard navigation flow
- Focus management and visibility
- Screen reader experience
- Logical content order
- Meaningful content and labels
- Dynamic content changes
- Zoom and responsive behavior
- Animations and motion
- Context-specific issues

### Recommended Testing Strategy

**1. Development Phase:**
- Use automated tools (axe, eslint-plugin-jsx-a11y)
- Keyboard test as you build
- Quick screen reader checks

**2. Pre-Commit:**
- Run automated accessibility tests
- Lint for accessibility issues

**3. Code Review:**
- Manual review of ARIA usage
- Check keyboard interaction patterns
- Review alt text quality

**4. Testing Phase:**
- Comprehensive keyboard testing
- Screen reader testing (NVDA/VoiceOver)
- Color contrast verification
- Zoom testing
- Mobile accessibility testing

**5. CI/CD:**
- Automated accessibility tests (pa11y-ci, axe)
- Lighthouse CI
- Fail builds on critical issues

**6. Pre-Release:**
- Full accessibility audit
- Testing with actual assistive technologies
- User testing with people with disabilities

## CI/CD Integration for Accessibility

### GitHub Actions with pa11y-ci

**File: .github/workflows/accessibility.yml**
```yaml
name: Accessibility Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  accessibility:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm ci

      - name: Build application
        run: npm run build

      - name: Start server
        run: |
          npm start &
          npx wait-on http://localhost:3000

      - name: Run pa11y-ci
        run: npx pa11y-ci

      - name: Upload results
        if: failure()
        uses: actions/upload-artifact@v3
        with:
          name: accessibility-report
          path: pa11y-results/
```

**File: .pa11yci**
```json
{
  "defaults": {
    "standard": "WCAG2AA",
    "timeout": 10000,
    "wait": 1000,
    "chromeLaunchConfig": {
      "args": ["--no-sandbox"]
    }
  },
  "urls": [
    "http://localhost:3000/",
    "http://localhost:3000/about",
    "http://localhost:3000/contact"
  ]
}
```

### GitHub Actions with axe-core

**File: .github/workflows/axe-tests.yml**
```yaml
name: Axe Accessibility Tests

on: [push, pull_request]

jobs:
  accessibility:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps

      - name: Build application
        run: npm run build

      - name: Start application
        run: |
          npm start &
          npx wait-on http://localhost:3000

      - name: Run accessibility tests
        run: npm run test:a11y

      - name: Upload test results
        if: always()
        uses: actions/upload-artifact@v3
        with:
          name: accessibility-results
          path: test-results/
```

**Test file: tests/accessibility.spec.js**
```javascript
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test.describe('Accessibility tests', () => {
  test('Homepage should not have accessibility violations', async ({ page }) => {
    await page.goto('http://localhost:3000/');

    const accessibilityScanResults = await new AxeBuilder({ page })
      .withTags(['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa'])
      .analyze();

    expect(accessibilityScanResults.violations).toEqual([]);
  });

  test('About page should not have accessibility violations', async ({ page }) => {
    await page.goto('http://localhost:3000/about');

    const accessibilityScanResults = await new AxeBuilder({ page }).analyze();

    expect(accessibilityScanResults.violations).toEqual([]);
  });
});
```

### Lighthouse CI

**File: .github/workflows/lighthouse.yml**
```yaml
name: Lighthouse CI

on: [push]

jobs:
  lighthouse:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm install
      - run: npm run build
      - run: npm install -g @lhci/cli
      - run: lhci autorun
```

**File: lighthouserc.json**
```json
{
  "ci": {
    "collect": {
      "staticDistDir": "./dist",
      "url": [
        "/index.html",
        "/about.html",
        "/contact.html"
      ]
    },
    "assert": {
      "preset": "lighthouse:recommended",
      "assertions": {
        "categories:accessibility": ["error", {"minScore": 0.9}],
        "categories:best-practices": ["warn", {"minScore": 0.9}]
      }
    },
    "upload": {
      "target": "temporary-public-storage"
    }
  }
}
```

### Pre-commit Hooks with Husky

**Install:**
```bash
npm install --save-dev husky lint-staged
npx husky install
```

**File: .husky/pre-commit**
```bash
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

npx lint-staged
```

**File: package.json**
```json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.html": [
      "pa11y"
    ]
  }
}
```

### ESLint for Accessibility

**Install:**
```bash
npm install --save-dev eslint-plugin-jsx-a11y
```

**File: .eslintrc.json**
```json
{
  "extends": [
    "plugin:jsx-a11y/recommended"
  ],
  "plugins": ["jsx-a11y"],
  "rules": {
    "jsx-a11y/alt-text": "error",
    "jsx-a11y/anchor-has-content": "error",
    "jsx-a11y/aria-props": "error",
    "jsx-a11y/aria-proptypes": "error",
    "jsx-a11y/aria-unsupported-elements": "error",
    "jsx-a11y/click-events-have-key-events": "error",
    "jsx-a11y/heading-has-content": "error",
    "jsx-a11y/html-has-lang": "error",
    "jsx-a11y/img-redundant-alt": "error",
    "jsx-a11y/label-has-associated-control": "error",
    "jsx-a11y/no-autofocus": "warn",
    "jsx-a11y/no-redundant-roles": "error"
  }
}
```

## Best Practices

### 1. Shift Left - Test Early
- Integrate accessibility into design phase
- Use automated tools during development
- Test components as they're built
- Don't leave accessibility for the end

### 2. Progressive Enhancement
- Start with semantic HTML
- Add JavaScript enhancements on top
- Ensure core functionality works without JavaScript
- Test with JavaScript disabled

### 3. Use ARIA Sparingly
- Prefer native HTML elements
- Only use ARIA when HTML isn't sufficient
- Follow ARIA authoring practices
- Test with screen readers

### 4. Focus on User Experience
- Test with real assistive technologies
- Get feedback from users with disabilities
- Consider cognitive and learning disabilities
- Think beyond screen readers

### 5. Document Accessibility Features
- Document keyboard shortcuts
- Provide accessibility statement
- Document known issues
- Provide contact for accessibility concerns

### 6. Regular Audits
- Quarterly accessibility audits
- Test new features before release
- Monitor accessibility metrics
- Track and fix issues promptly

### 7. Team Training
- Train developers on accessibility
- Include accessibility in code reviews
- Share accessibility resources
- Celebrate accessibility improvements

### 8. Automated + Manual Testing
- Use automated tools for quick feedback
- Perform manual testing for complex interactions
- Test with multiple screen readers
- Test on mobile devices

### 9. Performance Matters
- Large pages are harder to navigate
- Reduce complexity where possible
- Optimize for assistive technologies
- Test performance with AT enabled

### 10. Stay Updated
- WCAG guidelines evolve
- New ARIA patterns emerge
- Assistive technologies improve
- Follow accessibility community

## Accessibility Checklist

### Page-Level Checklist

**Structure:**
- [ ] Page has descriptive `<title>`
- [ ] HTML `lang` attribute is set
- [ ] One `<h1>` per page
- [ ] Heading hierarchy is logical (no skipped levels)
- [ ] Landmark regions are used correctly
- [ ] Skip navigation link is present

**Content:**
- [ ] All images have appropriate alt text
- [ ] Links are descriptive (not "click here")
- [ ] Content reading order is logical
- [ ] Language changes are marked with `lang` attribute
- [ ] Abbreviations are explained on first use

**Visual:**
- [ ] Color contrast meets WCAG AA (4.5:1)
- [ ] Color is not sole means of conveying information
- [ ] Text can be resized to 200%
- [ ] Page is usable in high contrast mode
- [ ] Content reflows at 320px width

**Keyboard:**
- [ ] All interactive elements are keyboard accessible
- [ ] Focus order is logical
- [ ] Focus indicator is visible (3:1 contrast)
- [ ] No keyboard traps
- [ ] Keyboard shortcuts don't conflict

**Forms:**
- [ ] All inputs have associated labels
- [ ] Required fields are marked
- [ ] Error messages are clear and helpful
- [ ] Errors are linked to fields (aria-describedby)
- [ ] Field groups use fieldset and legend

**Interactive:**
- [ ] Custom controls follow ARIA patterns
- [ ] Dynamic content changes are announced
- [ ] Loading states are communicated
- [ ] Error states are communicated
- [ ] Success states are communicated

**Media:**
- [ ] Videos have captions
- [ ] Audio has transcripts
- [ ] Media players are keyboard accessible
- [ ] Media doesn't auto-play with sound

**Testing:**
- [ ] Tested with keyboard only
- [ ] Tested with screen reader (NVDA/VoiceOver)
- [ ] Tested with automated tools (axe/Lighthouse)
- [ ] Tested at 200% zoom
- [ ] Tested in high contrast mode

### Component-Level Checklist

**Button:**
- [ ] Uses `<button>` element
- [ ] Has accessible name (text or aria-label)
- [ ] Responds to Enter and Space keys
- [ ] Has visible focus indicator
- [ ] Disabled state communicated (disabled attribute + aria-disabled)

**Link:**
- [ ] Uses `<a>` element with href
- [ ] Link text is descriptive
- [ ] External links indicated
- [ ] File downloads indicated with type and size
- [ ] Has visible focus indicator

**Form Input:**
- [ ] Has associated `<label>`
- [ ] Required fields marked (required + aria-required)
- [ ] Error state indicated (aria-invalid + aria-describedby)
- [ ] Help text linked (aria-describedby)
- [ ] Autocomplete attribute set where appropriate

**Modal:**
- [ ] Has role="dialog"
- [ ] Has aria-labelledby or aria-label
- [ ] Has aria-modal="true"
- [ ] Focus trapped within modal
- [ ] Focus returned to trigger on close
- [ ] Closes with Escape key
- [ ] Background content inert

**Dropdown Menu:**
- [ ] Trigger has aria-haspopup
- [ ] Trigger has aria-expanded
- [ ] Menu has role="menu"
- [ ] Items have role="menuitem"
- [ ] Arrow keys navigate menu
- [ ] Escape closes menu
- [ ] Focus returned to trigger on close

**Tabs:**
- [ ] Container has role="tablist"
- [ ] Tabs have role="tab"
- [ ] Panels have role="tabpanel"
- [ ] Active tab has aria-selected="true"
- [ ] Tab linked to panel (aria-controls)
- [ ] Panel linked to tab (aria-labelledby)
- [ ] Arrow keys navigate tabs
- [ ] Only active tab is in tab order

## Resources

### WCAG Guidelines
- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [WCAG 2.2 What's New](https://www.w3.org/WAI/WCAG22/quickref/)
- [Understanding WCAG 2.1](https://www.w3.org/WAI/WCAG21/Understanding/)
- [How to Meet WCAG (Quick Reference)](https://www.w3.org/WAI/WCAG21/quickref/)

### ARIA Documentation
- [ARIA Authoring Practices Guide (APG)](https://www.w3.org/WAI/ARIA/apg/)
- [Using ARIA](https://www.w3.org/TR/using-aria/)
- [ARIA in HTML](https://www.w3.org/TR/html-aria/)
- [WAI-ARIA 1.2 Specification](https://www.w3.org/TR/wai-aria-1.2/)

### Testing Tools
- [axe DevTools](https://www.deque.com/axe/devtools/)
- [Lighthouse](https://developers.google.com/web/tools/lighthouse)
- [WAVE Browser Extension](https://wave.webaim.org/extension/)
- [pa11y](https://pa11y.org/)
- [Accessibility Insights](https://accessibilityinsights.io/)

### Screen Readers
- [NVDA (Free)](https://www.nvaccess.org/)
- [JAWS](https://www.freedomscientific.com/products/software/jaws/)
- [VoiceOver (Built-in macOS/iOS)](https://www.apple.com/accessibility/voiceover/)
- [TalkBack (Built-in Android)](https://support.google.com/accessibility/android/answer/6283677)

### Learning Resources
- [WebAIM](https://webaim.org/)
- [A11y Project](https://www.a11yproject.com/)
- [Inclusive Components](https://inclusive-components.design/)
- [Deque University](https://dequeuniversity.com/)
- [Web Accessibility by Google (Udacity)](https://www.udacity.com/course/web-accessibility--ud891)
- [Microsoft Inclusive Design](https://www.microsoft.com/design/inclusive/)

### Articles and Guides
- [The A11Y Project Checklist](https://www.a11yproject.com/checklist/)
- [WebAIM Articles](https://webaim.org/articles/)
- [Smashing Magazine - Accessibility](https://www.smashingmagazine.com/category/accessibility/)
- [CSS-Tricks - Accessibility](https://css-tricks.com/tag/accessibility/)
- [A11ycasts with Rob Dodson](https://www.youtube.com/playlist?list=PLNYkxOF6rcICWx0C9LVWWVqvHlYJyqw7g)

### Component Libraries (Accessible)
- [Reach UI (React)](https://reach.tech/)
- [React Aria (Adobe)](https://react-spectrum.adobe.com/react-aria/)
- [Radix UI](https://www.radix-ui.com/)
- [Headless UI (Tailwind)](https://headlessui.com/)
- [Chakra UI](https://chakra-ui.com/)
- [Material-UI](https://mui.com/)

### Legal Resources
- [ADA Requirements](https://www.ada.gov/)
- [Section 508 Standards](https://www.section508.gov/)
- [European Accessibility Act](https://ec.europa.eu/social/main.jsp?catId=1202)
- [UK Accessibility Regulations](https://www.gov.uk/guidance/accessibility-requirements-for-public-sector-websites-and-apps)

### Community
- [A11y Slack](https://web-a11y.slack.com/)
- [WebAIM Discussion List](https://webaim.org/discussion/)
- [A11y Weekly Newsletter](https://a11yweekly.com/)
- [Accessibility Talks YouTube](https://www.youtube.com/@accessibilitytalks)

### Books
- "Accessibility for Everyone" by Laura Kalbag
- "Inclusive Design Patterns" by Heydon Pickering
- "Form Design Patterns" by Adam Silver
- "Apps For All: Coding Accessible Web Applications" by Heydon Pickering

### Browser Extensions
- [axe DevTools](https://www.deque.com/axe/browser-extensions/)
- [WAVE Evaluation Tool](https://wave.webaim.org/extension/)
- [Accessibility Insights](https://accessibilityinsights.io/)
- [Lighthouse](https://chrome.google.com/webstore/detail/lighthouse/)
- [Colorblindly](https://chrome.google.com/webstore/detail/colorblindly/)
- [HeadingsMap](https://chrome.google.com/webstore/detail/headingsmap/)

---

## Integration with Other Skills

**Works with:**
- `code-reviewer` - Review accessibility in code reviews
- `test-generator` - Generate accessibility tests
- `ci-cd-setup` - Integrate accessibility testing in CI/CD
- `documentation-generator` - Document accessibility features
- `security-scanner` - Accessibility and security overlap

**When to use this skill:**
- During component development
- Before pull request submission
- When setting up CI/CD pipelines
- When preparing for accessibility audits
- When fixing accessibility issues
- When implementing new UI patterns
