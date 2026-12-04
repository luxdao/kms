<p align="center"><img src=".github/hero.svg" alt="math" width="880"></p>

# Lux Math Library

A comprehensive mathematical utilities library for the Lux ecosystem.

## Features

- **Big integer utilities**: `HexOrDecimal256`, `ParseBig256`, `U256`, `BigPow` etc.
- **Safe arithmetic**: Overflow-checked `SafeAdd`, `SafeSub`, `SafeMul`
- **Bit operations**: XOR, AND, compression utilities
- **Set operations**: Efficient set implementations including bit sets
- **Data structures**: Linked lists, hash maps, heaps
- **Averagers**: Time-windowed averaging utilities

## Installation

```bash
go get lux.network/math
```

## Package Structure

| Package | Description |
|---------|-------------|
| `lux.network/math` | Root package with re-exports for backwards compatibility |
| `lux.network/math/big` | Big integer utilities (HexOrDecimal256, U256, parsing) |
| `lux.network/math/safe` | Overflow-safe arithmetic operations |
| `lux.network/math/bit` | Bit manipulation utilities |
| `lux.network/math/set` | Set data structures |
| `lux.network/math/linked` | Linked data structures |
| `lux.network/math/heap` | Heap implementations |

## Usage

```go
// Import root package (re-exports from subpackages)
import "lux.network/math"

// Or import specific subpackages directly
import (
    "lux.network/math/big"
    "lux.network/math/safe"
    "lux.network/math/set"
)
```

### Big Integer Operations

```go
import "lux.network/math/big"

// Parse hex or decimal
val, _ := big.ParseBig256("0x1234")

// 256-bit unsigned operations
result := big.U256(someInt)

// Power operation
power := big.BigPow(2, 256)
```

### Safe Arithmetic

```go
import "lux.network/math/safe"

// Returns (result, overflow bool)
sum, overflow := safe.SafeAdd(a, b)
product, overflow := safe.SafeMul(x, y)

// Returns (result, error)
sum, err := safe.Add64(a, b)
```

## License

See the LICENSE file for licensing terms.