Code architecture:
- Characters are an object with flags for state and methods for behavior
- Characters go in one big array
- Characters array is looped over every frame and methods in the character are called based on state 
- Game state is separate from the characters
- No threads