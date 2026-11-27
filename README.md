# Code Audit: Coding Guidelines and Standards

This repository contains my analysis of bugs and f ormatting improvements applied to the code review challenges.

---

## Find the bug in the code (HTML)

### 1. Bug Found
* **Unclosed `<p>` tag:** The second paragraph inside the "About me" container opens with `<p>`, but is never closed with `</p>` before the closing `</div>` tag.

### 2. Coding Standards & Best Practices Improvements
* **Proper Indentation:** Organized the indentation of child elements (`<h1>`, `<h2>`, `<p>`) inside their parent containers (`<div>`, `<body>`) to improve code readability.
* **Complete HTML5 Structure:** Added the `<!DOCTYPE html>` declaration, the `lang="en"` attribute, and the `<head>` section with basic metadata.
* **Tag Consistency:** Placed the `<h2>About me</h2>` heading on a single line to match the formatting of `<h1>`.

### 3. Fixed Code
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>My Page</title>
  </head>
  <body>
    <div>
      <h1>Welcome to my page!</h1>
      <p>Here you will find all sorts of interesting information</p>
    </div>
    <div>
      <h2>About me</h2>
      <p>
        I am a developer who loves to create websites and apps. I also enjoy
        playing video games and reading books in my spare time.
      </p>
    </div>
  </body>
</html>
```

## What best practices are missing? (HTML)

### 1. Missing Best Practices
* **Lack of Semantic HTML:** Instead of using generic `<div>` tags for everything, semantic elements like `<header>`, `<main>`, and `<section>` should be used to give meaning to the page structure and improve accessibility/SEO.
* **Missing Document Boilerplate:** The document lacks `<!DOCTYPE html>`, the `lang` attribute on `<html>`, and the `<head>` tag (including `<meta charset="UTF-8">` and `<title>`).
* **Inconsistent Indentation & Formatting:** Child elements (`<h1>`, `<h2>`, `<p>`) are not properly indented inside their parent containers, and the closing `</div>` tags do not align with their opening tags.
* **Unclosed Tag:** The second `<p>` tag is missing its closing `</p>` tag.

### 2. Refactored Code (Following Best Practices)
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My Page</title>
  </head>
  <body>
    <header>
      <h1>Welcome to my page!</h1>
      <p>Here you will find all sorts of interesting information</p>
    </header>
    <main>
      <section>
        <h2>About me</h2>
        <p>
          I am a developer who loves to create websites and apps. I also enjoy
          playing video games and reading books in my spare time.
        </p>
      </section>
    </main>
  </body>
</html>
```

## Choosing variable names (JavaScript)

### 1. What is this code about?
This function takes an array of numbers and **calculates the sum of all positive numbers** (ignoring negative values and zero).

### 2. Naming Issues Found
* **Vague function name (`calc`):** "calc" is an abbreviation that does not explain *what* is being calculated. A function name should clearly describe its action and purpose (e.g., `sumPositiveNumbers`).
* **Abbreviated parameter name (`nums`):** Avoiding unnecessary abbreviations like `nums` in favor of `numbers` makes the code easier to read.
* **Generic accumulator (`total`):** Naming the accumulator `positiveSum` immediately clarifies what value is being stored and returned.

### 3. Refactored Code (Self-Documenting Names)
```javascript
function sumPositiveNumbers(numbers) {
  let positiveSum = 0;

  for (let i = 0; i < numbers.length; i++) {
    if (numbers[i] > 0) {
      positiveSum += numbers[i];
    }
  }

  return positiveSum;
}

const sampleNumbers = [1, -2, 3, -4, 5, -6, 7, -8, 9, -10];
console.log(sumPositiveNumbers(sampleNumbers));
```
### 4. Takeaway ("Can you read it now?")
By replacing abbreviated, generic names (`calc`, `nums`, `total`) with clear, descriptive identifiers (`sumPositiveNumbers`, `numbers`, `positiveSum`), the code becomes **self-documenting**—anyone reading it can immediately understand its purpose without needing extra comments.
