# UtilityLibraries
Contained in: `NetworkSimulation/src/UtilityLibraries`.
It contains some useful helper functions which are used a lot in the project - e.g. for calculating checksums or converting "192.168.0.1" to the vector {192, 168, 0, 1}.

## StringUtils
**StringUtils** contains functions for operating on strings. It has the following functions:

- `to_lower(std::string s) : std::string` returns the string `s` as lowercase.
- `is_valid_ipv4(std::string ipv4) : bool` returns true if the string `ipv4` is a valid IPv4 address.
- `string_to_ipv4_address(std::string ipv4) : std::vector<char>` returns a char vector which is the ipv4 string converted to a byte sequence. I.e. it would convert "192.168.0.1" to the char vector {192, 168, 0, 1}. Note that this function utilizes `is_valid_ipv4(std::string ipv4)` to check if your string is a valid IPv4 address, and, if not, an exception is thrown. 

### Comments on `is_valid_ipv4()`
This function might look a little weird, but it's actually just a finite automata for the language of IPv4 addresses. It looks like this:
![finite_automata_valid_ipv4_address drawio](https://github.com/Er1kFalk/NetworkSimulation/assets/76949398/6d17bd32-206b-4aca-9b25-8dffe42229df)


I.e. `is_valid_ipv4()` just implements this automata.