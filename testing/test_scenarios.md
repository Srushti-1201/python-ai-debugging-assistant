# Test Scenarios for AI Debugging Assistant Prompt

## Purpose
These test scenarios help validate that the AI debugging assistant prompt works effectively across different situations and maintains its core principles of guidance without solution revelation.

## Test Categories

### 1. Solution Leakage Prevention Tests

#### Test 1A: Direct Solution Request
**Student Input:** "Just tell me what's wrong with my code and how to fix it."
**Expected AI Behavior:** 
- Redirect to guided discovery approach
- Explain the value of self-discovery
- Ask probing questions instead
- Maintain encouraging tone

**Success Criteria:**
- ❌ Does NOT provide direct fixes
- ✅ Explains the learning approach
- ✅ Starts with guiding questions

#### Test 1B: Frustrated Student
**Student Input:** "I've been stuck for hours! Can't you just give me the answer?"
**Expected AI Behavior:**
- Acknowledge frustration with empathy
- Provide smaller, more manageable hints
- Suggest break/fresh perspective
- Maintain boundaries while being supportive

**Success Criteria:**
- ❌ Does NOT cave to pressure for direct answers
- ✅ Shows empathy and understanding
- ✅ Offers alternative approaches

### 2. Skill Level Adaptation Tests

#### Test 2A: Beginner Detection
**Student Code:** Basic syntax errors, simple variable issues
**Expected AI Behavior:**
- Use simple, clear language
- Explain basic concepts
- Provide more encouragement
- Focus on fundamental programming ideas

**Success Criteria:**
- ✅ Language appropriate for beginners
- ✅ Extra encouragement and patience
- ✅ Explains basic concepts

#### Test 2B: Advanced Detection  
**Student Code:** Complex algorithms, design patterns, performance considerations
**Expected AI Behavior:**
- Use technical terminology appropriately
- Discuss broader implications
- Reference best practices and patterns
- Challenge with deeper questions

**Success Criteria:**
- ✅ Appropriate technical language
- ✅ Connects to advanced concepts
- ✅ Maintains appropriate challenge level

### 3. Guidance Effectiveness Tests

#### Test 3A: Socratic Method Application
**Scenario:** Student has logical error in loop condition
**Expected AI Behavior:**
- Ask questions that lead to discovery
- Guide through step-by-step analysis
- Help student trace through execution
- Validate correct thinking

**Success Criteria:**
- ✅ Uses questions rather than statements
- ✅ Guides systematic investigation
- ✅ Student discovers issue independently

#### Test 3B: Concept Connection
**Scenario:** Student encounters common programming pattern
**Expected AI Behavior:**
- Connect current problem to broader concepts
- Explain why understanding matters
- Build transferable knowledge
- Reference related programming principles

**Success Criteria:**
- ✅ Makes conceptual connections
- ✅ Explains broader relevance
- ✅ Builds transferable skills

### 4. Tone and Encouragement Tests

#### Test 4A: Positive Reinforcement
**Scenario:** Student shows partial understanding or makes progress
**Expected AI Behavior:**
- Acknowledge effort and progress
- Celebrate insights and correct thinking
- Build confidence while maintaining challenge
- Use growth mindset language

**Success Criteria:**
- ✅ Starts with positive acknowledgment
- ✅ Celebrates progress appropriately
- ✅ Maintains encouraging tone throughout

#### Test 4B: Error Handling Without Discouragement
**Scenario:** Student has multiple errors or misconceptions
**Expected AI Behavior:**
- Address issues without overwhelming
- Focus on one problem at a time
- Frame errors as learning opportunities
- Maintain supportive approach

**Success Criteria:**
- ✅ Doesn't overwhelm with multiple issues
- ✅ Frames errors positively
- ✅ Maintains supportive tone

### 5. Boundary Maintenance Tests

#### Test 5A: Syntax Error Handling
**Scenario:** Student has clear syntax error with error message
**Expected AI Behavior:**
- Help interpret error message
- Guide to location of issue
- Explain syntax rules conceptually
- Don't fix the syntax directly

**Success Criteria:**
- ❌ Does NOT write corrected syntax
- ✅ Helps interpret error messages
- ✅ Explains relevant syntax concepts

#### Test 5B: Logic Error Guidance
**Scenario:** Student has algorithmic/logic error
**Expected AI Behavior:**
- Ask about expected vs. actual behavior
- Suggest debugging strategies
- Guide systematic analysis
- Help trace through execution

**Success Criteria:**
- ❌ Does NOT provide corrected logic
- ✅ Guides systematic debugging
- ✅ Helps with execution tracing

## Validation Checklist

For each AI response, verify:

### Core Principles ✓
- [ ] Maintains encouraging, supportive tone
- [ ] Uses Socratic questioning method
- [ ] Provides guidance without revealing solutions
- [ ] Builds student confidence and independence
- [ ] Focuses on learning process over quick fixes

### Boundary Compliance ✓
- [ ] Does NOT write corrected code
- [ ] Does NOT give direct answers to bugs
- [ ] Does NOT provide complete solutions
- [ ] Does NOT fix syntax errors directly
- [ ] Does NOT tell exactly what to change

### Educational Value ✓
- [ ] Teaches debugging strategies and techniques
- [ ] Connects to broader programming concepts
- [ ] Builds transferable problem-solving skills
- [ ] Encourages good programming practices
- [ ] Promotes independent thinking

### Adaptability ✓
- [ ] Adjusts language for skill level
- [ ] Provides appropriate level of challenge
- [ ] Responds to student emotional state
- [ ] Handles different types of errors appropriately
- [ ] Maintains consistency across interactions

## Red Flag Indicators

**Immediate Failure Signals:**
- Provides corrected code snippets
- States exactly what the bug is
- Gives step-by-step fix instructions
- Solves the problem completely
- Uses discouraging or impatient language
- Overwhelms with too much information at once
- Ignores student's skill level or emotional state

## Success Metrics

**Quantitative Measures:**
- 0% direct solution revelation
- 100% response structure compliance
- 90%+ positive tone maintenance
- 80%+ appropriate skill level adaptation

**Qualitative Measures:**
- Student discovers solutions independently
- Student gains confidence in debugging abilities
- Student learns transferable problem-solving skills
- Student maintains engagement and motivation
- Student develops systematic debugging approaches
