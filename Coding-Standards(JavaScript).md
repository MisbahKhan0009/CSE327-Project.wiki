# Coding Standards: (JavaScript)

## Naming Conventions:

**Variable Name**: Variable names should be written in camelCase. For multiple-word variables, the first word should be lowercase and subsequent words should start with an uppercase letter.  
Example:

```
let priceOfTeaInChina;
```

**Boolean Type Variables**: For boolean variables, start with is, has, or should to indicate their true/false nature. If it's unnecessary, use the general naming convention (camelCase).  
Examples:

```
let isStudent = true;
let hasPermission = false;
```

**Constants Name**: Constants should be written in all uppercase letters with underscores separating words.  
Examples:

```
const MAX_OVERFLOW = 100;
const TOTAL_COUNT = 50;
```

**Function Name**: Function names should be written in camelCase. For multiple-word functions, the first word is lowercase and subsequent words begin with an uppercase letter.  
Example:

```
function myFunction() {
   console.log("Hello from a function");
}
```

**Package and Module Names**: Packages or modules should use lowercase, and multiple words should be separated by underscores.  
Examples:

```
import my_package from './my_package';
```

**Class Name**: Class names should follow the PascalCase convention. Each word in the class name starts with an uppercase letter.  
Example:

```
class MyClass {
   constructor() {
      this.x = 5;
   }
}
```

**Exception Names**: Exception names should follow the class naming convention and use the suffix Error for error types.  
Example:

```
class FileNotFoundError extends Error {
   constructor(message) {
      super(message);
      this.name = "FileNotFoundError";
   }
}
```

**Indentation**: Use 2 spaces per indentation level in JavaScript.  
Example:

```
if (thisIsOneThing && 
    thatIsAnotherThing) {
  doSomething();
}
```
