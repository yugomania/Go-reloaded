# Go Text Modifier 📝

A command-line tool written in Go that reads a text file, applies a series of transformations, and writes the result to an output file.

---

## 📁 Project Structure

```
your-project/
├── main.go            → entry point, reads/writes files
├── process.go         → word transformations (hex, bin, up, low, cap, an)
├── punctuation.go     → punctuation & quote fixing
└── process_test.go    → unit tests
```

---

## 🚀 Usage

```bash
go run . <input_file> <output_file>
```

### Example

```bash
echo "it (cap) was the best of times (up, 2)" > sample.txt
go run . sample.txt result.txt
cat result.txt
# → It was the best of TIMES
```

---

## ✨ Features

### 1. Hexadecimal Conversion `(hex)`
Replaces the word before it with its decimal equivalent (input must be a hex number).

```
"1E (hex) files were added" → "30 files were added"
```

### 2. Binary Conversion `(bin)`
Replaces the word before it with its decimal equivalent (input must be a binary number).

```
"It has been 10 (bin) years" → "It has been 2 years"
```

### 3. Uppercase `(up)`
Converts the word before it to uppercase.

```
"Ready, set, go (up)!" → "Ready, set, GO!"
```

### 4. Lowercase `(low)`
Converts the word before it to lowercase.

```
"I should stop SHOUTING (low)" → "I should stop shouting"
```

### 5. Capitalize `(cap)`
Capitalizes the first letter of the word before it.

```
"Welcome to the brooklyn bridge (cap)" → "Welcome to the brooklyn Bridge"
```

### 6. Multiple Word Transforms `(up, N)` `(low, N)` `(cap, N)`
Transforms the specified number of words before the tag.

```
"this is so exciting (up, 2)" → "this is SO EXCITING"
"IT WAS THE (low, 3)"         → "it was the"
"age of foolishness (cap, 3)" → "Age Of Foolishness"
```

### 7. Punctuation Fixing
Punctuation marks (`.` `,` `!` `?` `:` `;`) are placed close to the previous word with a space after them. Groups like `...` or `!?` are kept together.

```
"kinda boring ,what do you think ?" → "kinda boring, what do you think?"
"I was thinking ... right"          → "I was thinking... right"
```

### 8. Quote Fixing `' '`
Single quotes are placed directly next to the words they surround with no spaces inside.

```
"' awesome '"                        → "'awesome'"
"' I am the greatest in the world '" → "'I am the greatest in the world'"
```

### 9. A → An
Automatically changes `a` to `an` when the next word starts with a vowel (`a e i o u`) or `h`.

```
"There was a amazing rock" → "There was an amazing rock"
"It was a hero"            → "It was an hero"
```

---

## 📦 Packages Used

| Package | Purpose |
|---|---|
| `os` | Reading and writing files, command-line arguments |
| `fmt` | Printing to the terminal |
| `strings` | Splitting, joining, and transforming text |
| `strconv` | Converting between strings and numbers |
| `unicode` | Working with individual characters |

---

## 🧪 Running Tests

```bash
go test ./...
```

Expected output:
```
ok      your-project    0.002s
```

---

## 📖 How It Works — Full Pipeline

```
Input file
    ↓
os.ReadFile()          → read raw bytes
    ↓
string(data)           → convert to text
    ↓
strings.Fields()       → split into words
    ↓
processWords()         → handle (hex)(bin)(up)(low)(cap)
    ↓
fixPunctuation()       → fix punctuation spacing
    ↓
fixAn()                → fix a → an
    ↓
strings.Join()         → join words back into text
    ↓
fixQuotes()            → fix quote spacing
    ↓
os.WriteFile()         → write to output file
```

---

## 💡 Example — Full Run

**Input (`sample.txt`):**
```
it (cap) was the best of times, it was the worst of times (up) , it was the age of foolishness (cap, 3) , IT WAS THE (low, 3) winter of despair. There was a amazing journey ahead !
```

**Command:**
```bash
go run . sample.txt result.txt
```

**Output (`result.txt`):**
```
It was the best of times, it was the worst of TIMES, it was The Age Of foolishness, it was the winter of despair. There was an amazing journey ahead!
```

---

## 👨‍💻 Author

Built as a learning project to explore Go's file system API, string manipulation, and number conversion.
