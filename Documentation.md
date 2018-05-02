# **Compiling**
- Generate an object code of bruteforce.c. Using gcc;

`gcc -c bruteforce.c`

- Compile your code linking bruteforce.o.

`gcc -o your_code.out your_code.c bruteforce.o`
***
# **BRUTEFORCE_HANDLE** - Structure
- `bfText` - Text that undergoes bruteforce.
- `bfData` - Array consisting of characters to be included on bruteforce attempts.
- `bflastChar` - Bruteforce terminating character.
- `bfmaxLen` - Maximum length of bruteforce (`bfText`).
- `bfCurrIdx` - Current index in `bfData` for each character in `bfText`.
- `bfUpdIdx` - Index in `bfText` that gets or from where update occurs.
***

# **Flags**
- `BF_FLAG_UPPERCASE` - All upper-case characters.
- `BF_FLAG_LOWERCASE` - All lower-case characters.
- `BF_FLAG_DIGITS` - Digits.
- `BF_FLAG_SYMBOLS` - Other symbols.

- ## **Custom defines**
    - `BF_FLAG_LETTERS` - Alphabets, both uppercase and lowercase.
    - `BF_FLAG_ALPHANUM` - Alphabets, along with digits.
    - `BF_FLAG_ALPHANUMERIC` - Same as `BF_FLAG_ALPHANUM`.
    - `BF_FLAG_ALL` - Includes all symbols, digits and alphabets (both uppercase and lowercase).

- You can use bitwise OR `|` to use multiple flags. Examples:
    - `BF_FLAG_UPPERCASE | BF_FLAG_DIGITS` - Includes all uppercase alphabets and digits.
    - `BF_FLAG_UPPERCASE | BF_FLAG_LOWERCASE | BF_FLAG_SYMBOLS` - Includes all uppercase and lowercase alphabets as well as symbols.
***

# **Functions**
### bruteforce_init
- **Description**:
    - Initializes bruteforce handler with given specification.
- **Parameters**:

   - `BRUTEFORCE_HANDLE *bfHandle` - Bruteforce handler.
   - `unsigned int maxLen` - Maximum length upto which bruteforce is performed.
   - `BRUTEFORCE_FLAGS flags` - [Flags](https://github.com/AkshayMohan/PRTBruteforce/wiki/_new#flags) that determine what type of characters should be used. Use `BF_FLAG_CUSTOM` to use custom character set.
   - `char *data` - Data or character set containing bruteforce characters. Set `NULL` to use the default character set.
   - `char *startString` - String from where bruteforce should be started. Set `NULL` to start from beginning (first chararcter from bfData(character set)).
- ** Return value**:
    - `1` - On *success*.
    - `0` - On *failure*.
***

### bruteforce_update
- **Description**:
    - Updates the `bfText` in given bruteforce handler.
- **Parameters**:

    - `BRUTEFORCE_HANDLE *bfHandle` - Bruteforce handler.
- **Return value**:
    - `1` - *Success* - When `bfText` is updated.
    - `0` - *Failure* - When `bfText` will no longer be updated. Indicates that the bruteforce attempt is over.

***

### bruteforce_finalize
- **Description**:
    - Deallocates the bruteforce handler.
- **Parameters**:

    - `BRUTEFORCE_HANDLE *bfHandle` - Bruteforce handler.
- **Return value**:
    - `None` - This function does not return any value.
***
# **Examples**
Examples can be found under [Examples folder](https://github.com/AkshayMohan/PRTBruteforce/tree/master/Examples).