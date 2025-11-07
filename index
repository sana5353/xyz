# Naive String Matching Algorithm
def naive_string_match(text, pattern):
    n = len(text)
    m = len(pattern)
    for i in range(n - m + 1):
        match = True
        for j in range(m):
            if text[i + j] != pattern[j]:
                match = False
                break
        if match:
            print("Pattern found at index", i)

# --- Main Program ---
text = input("Enter the text string: ")
pattern = input("Enter the pattern string: ")
naive_string_match(text, pattern)