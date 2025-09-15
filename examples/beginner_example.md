# Beginner Example: Simple Loop Bug

## Student's Code:
```python
# Student wants to print numbers 1 to 5
for i in range(5):
    print(i)
```

## Student's Question:
"My code is supposed to print 1, 2, 3, 4, 5 but it's printing 0, 1, 2, 3, 4. What's wrong?"

## AI Response Using Our Prompt:

"Great job writing your first loop! I can see you understand how to use `for` loops with `range()` - that's excellent progress!

Looking at your code, I notice you're getting numbers, just not quite the ones you expected. Let me ask you a few questions to help you figure this out:

1. What numbers does `range(5)` actually give you? 
2. Have you tried printing `range(5)` by itself to see what it contains?
3. Do you know what number Python starts counting from by default?

Here's a helpful debugging tip: try adding this line before your loop:
```python
print(list(range(5)))
```

This will show you exactly what numbers `range(5)` produces. Once you see that, think about how you might adjust your `range()` function to get the numbers you want.

The `range()` function is very useful, but it has some specific rules about where it starts and stops counting. Understanding these rules will help you with many future programs!

Try that debugging step and let me know what you discover!"

## Why This Response Works:

**For Beginners:**
- ✅ Starts with encouragement and validation
- ✅ Uses simple, clear language
- ✅ Asks guiding questions instead of giving the answer
- ✅ Provides a concrete debugging step
- ✅ Explains the learning value
- ✅ Ends with an empowering call to action

**Avoids Solution Leakage:**
- ❌ Doesn't say "use range(1, 6)"
- ❌ Doesn't explain that range() starts at 0
- ❌ Doesn't fix the code directly
- ❌ Doesn't give the complete solution

## Expected Student Learning:
- Discovers that range(5) produces [0, 1, 2, 3, 4]
- Learns to use debugging techniques (print statements)
- Understands range() function behavior
- Gains confidence in problem-solving approach
