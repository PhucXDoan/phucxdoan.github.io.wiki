# The Point.

Microcontrollers have registers
that need to be configured
so that peripherals operate
as the programmer intended.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/442ecf09-b30c-4947-9a2c-5857f25df32b" width="600px"></kbd></p>&nbsp;

Because registers can contain multiple fields --
each for a specific purpose --
modifying a register typically involves
masking and shifting multiple values together.

```c
CRC->CR = (CRC->CR & ~( CRC_CR_REV_OUT_Msk
                      | CRC_CR_REV_IN_Msk
                      | CRC_CR_POLYSIZE_Msk
         )) | (false << CRC_CR_REV_OUT_Pos  )  // Don't reverse the output bits.
            | (0b00  << CRC_CR_REV_IN_Pos   )  // Don't reverse the input bits.
            | (0b10  << CRC_CR_POLYSIZE_Pos ); // 8-bit polynomial.
```

Manually masking and shifting is very error-prone
because it's easy to make a typo,
especially when copy-pasting.

```c
//             Typo!
//              vv
CRC->CR = (CRC->DR & ~( CRC_CR_REV_OUT_Msk
                      | CRC_CR_REV_IN_Msk
                      | CRC_CR_POLYSIZE_Msk
         )) | (false << CRC_CR_REV_OUT_Pos  )  // Don't reverse the output bits.
            | (0b00  << CRC_CR_REV_IN_Pos   )  // Don't reverse the input bits.
            | (0b10  << CRC_CR_POLYSIZE_Pos ); // 8-bit polynomial.
```

In this article,
I'll go over a set of macros
that I've come up with
that can make this whole process of modifying registers
practically typo-free.

```c
CMSIS_SET
(
    CRC     , CR   ,
    REV_OUT , false, // Don't reverse the output bits.
    REV_IN  , 0b00 , // Don't reverse the input bits.
    POLYSIZE, 0b10 , // 8-bit polynomial.
);
```

The macro definitions are as so:

```c
#define CONCAT_(LEFT, RIGHT)                                        LEFT##RIGHT
#define CONCAT(L, R)                                                CONCAT_(L, R)
#define _PARENTHESES                                                ()
#define _EXPAND_0(...)                                              _EXPAND_1(_EXPAND_1(_EXPAND_1(__VA_ARGS__)))
#define _EXPAND_1(...)                                              _EXPAND_2(_EXPAND_2(_EXPAND_2(__VA_ARGS__)))
#define _EXPAND_2(...)                                              __VA_ARGS__
#define _MAP__(FUNCTION, SHARED, FIRST, SECOND, ...)                FUNCTION(SHARED, FIRST, SECOND) __VA_OPT__(_MAP_ _PARENTHESES (FUNCTION, SHARED, __VA_ARGS__))
#define _MAP_()                                                     _MAP__
#define _MAP(FUNCTION, PERIPHERAL_REGISTER, ...)                    __VA_OPT__(_EXPAND_0(_MAP__(FUNCTION, PERIPHERAL_REGISTER, __VA_ARGS__)))
#define _MAKE_BITMASK(PERIPHERAL_REGISTER, FIELD, VALUE)            | CONCAT(CONCAT(PERIPHERAL_REGISTER##_, FIELD##_), Msk)
#define _SHIFT_INTO_POSITION(PERIPHERAL_REGISTER, FIELD, VALUE)     | (((VALUE) << CONCAT(CONCAT(PERIPHERAL_REGISTER##_, FIELD##_), Pos)) & CONCAT(PERIPHERAL_REGISTER##_, FIELD##_Msk))

#define CMSIS_READ(PERIPHERAL_REGISTER, VARIABLE, FIELD)            ((u32) (((VARIABLE) & CONCAT(CONCAT(CONCAT(PERIPHERAL_REGISTER, _), FIELD##_), Msk)) >> CONCAT(CONCAT(CONCAT(PERIPHERAL_REGISTER, _), FIELD##_), Pos)))
#define CMSIS_WRITE(PERIPHERAL_REGISTER, VARIABLE, FIELD_VALUES...) ((void) ((VARIABLE) = ((VARIABLE) & ~(0 _MAP(_ZEROING, PERIPHERAL_REGISTER, FIELD_VALUES))) _MAP(_SHIFT_INTO_POSITION, PERIPHERAL_REGISTER, FIELD_VALUES)))
#define CMSIS_SET(PERIPHERAL, REGISTER, FIELD_VALUES...)            CMSIS_WRITE(CONCAT(PERIPHERAL##_, REGISTER), PERIPHERAL->REGISTER, FIELD_VALUES)
#define CMSIS_GET(PERIPHERAL, REGISTER, FIELD)                      CMSIS_READ (CONCAT(PERIPHERAL##_, REGISTER), PERIPHERAL->REGISTER, FIELD       )
#define CMSIS_GET_FROM(VARIABLE, PERIPHERAL, REGISTER, FIELD)       CMSIS_READ (CONCAT(PERIPHERAL##_, REGISTER), VARIABLE            , FIELD       )
```

Before we dig more into how these macros work,
let's go over some more context
about these registers we're working with.





# Read-Modify-Writes.

Microcontrollers can be configured
by having the CPU do reads and writes
to specific memory addresses.

For example,
on the STM32H533RET6,
the following code will configure the CRC peripheral
to use an 8-bit polynomial.

```c
// Read.
uint32_t tmp = *(volatile uint32_t*) 0x50023008;

// Modify.
tmp = (tmp & ~0x18) | 0x10;

// Write.
*(volatile uint32_t*) 0x50023008 = tmp;
```

Hence _**RMW**_ for the three parts of _**Read, Modify, Write**_.

Breaking it down:

1. `bits[4:3]` of the 32-bit value located at the address `0x50023008`
is the field `POLYSIZE` (as in *"Polynomial Size"*).

2. The entire 32-bit value located at the address `0x50023008`
is called the `CR` register (as in *"Control Register"*).
The reference manual states that this register has an offset of `0x08`.

3. The `CR` register is part of the peripheral
called `CRC` (as in *"Cyclic Redundancy Check"*).
The reference manual states that this peripheral
can be found starting at address `0x50023000`.

Therefore `0x50023000 + 0x08 = 0x50023008`.

But it's obviously absurd to remember all of this,
so one of the things that can be done
is to declare structures that group registers together
and assign them names
so that they can be found easily within the reference manual.

Luckily,
this has already been done through a standard called CMSIS
where ST (the company that made the STM32H533RET6)
will provide a device header that'll have all of these definitions.

```c
#define PERIPH_BASE_S     (0x50000000UL) /*!< Peripheral secure base address         */
#define AHB1PERIPH_BASE_S (PERIPH_BASE_S + 0x00020000UL)
#define CRC_BASE_S        (AHB1PERIPH_BASE_S + 0x03000UL)
#define CRC_S             ((CRC_TypeDef *) CRC_BASE_S)
#define CRC               CRC_S

/**
  * @brief CRC calculation unit
  */
typedef struct
{
  __IO uint32_t DR;             /*!< CRC Data register,                           Address offset: 0x00 */
  __IO uint32_t IDR;            /*!< CRC Independent data register,               Address offset: 0x04 */
  __IO uint32_t CR;             /*!< CRC Control register,                        Address offset: 0x08 */
       uint32_t RESERVED2;      /*!< Reserved,                                                    0x0C */
  __IO uint32_t INIT;           /*!< Initial CRC value register,                  Address offset: 0x10 */
  __IO uint32_t POL;            /*!< CRC polynomial register,                     Address offset: 0x14 */
} CRC_TypeDef;
```

We can thus slightly simplify our RMW.

```c
// Read.
uint32_t tmp = CRC->CR;

// Modify.
tmp = (tmp & ~0x18) | 0x10;

// Write.
CRC->CR = tmp;
```

However,
we are still having to make the bitmask needed to configure the `POLYSIZE` field.

Luckily,
the same CMSIS device header also defines macros
for the starting bit position
and the bitmask needed;
this is done for every field,
for every register,
for all peripheral.

```c
/******************************************************************************/
/*                                                                            */
/*                          CRC calculation unit                              */
/*                                                                            */
/******************************************************************************/
/*******************  Bit definition for CRC_DR register  *********************/
#define CRC_DR_DR_Pos                       (0U)
#define CRC_DR_DR_Msk                       (0xFFFFFFFFUL << CRC_DR_DR_Pos)         /*!< 0xFFFFFFFF */
#define CRC_DR_DR                           CRC_DR_DR_Msk                           /*!< Data register bits */

/*******************  Bit definition for CRC_IDR register  ********************/
#define CRC_IDR_IDR_Pos                     (0U)
#define CRC_IDR_IDR_Msk                     (0xFFFFFFFFUL << CRC_IDR_IDR_Pos)       /*!< 0xFFFFFFFF */
#define CRC_IDR_IDR                         CRC_IDR_IDR_Msk                         /*!< General-purpose 32-bits data register bits */

/********************  Bit definition for CRC_CR register  ********************/
#define CRC_CR_RESET_Pos                    (0U)
#define CRC_CR_RESET_Msk                    (0x1UL << CRC_CR_RESET_Pos)             /*!< 0x00000001 */
#define CRC_CR_RESET                        CRC_CR_RESET_Msk                        /*!< RESET the CRC computation unit bit */
#define CRC_CR_POLYSIZE_Pos                 (3U)
#define CRC_CR_POLYSIZE_Msk                 (0x3UL << CRC_CR_POLYSIZE_Pos)          /*!< 0x00000018 */
#define CRC_CR_POLYSIZE                     CRC_CR_POLYSIZE_Msk                     /*!< Polynomial size bits */
#define CRC_CR_POLYSIZE_0                   (0x1UL << CRC_CR_POLYSIZE_Pos)          /*!< 0x00000008 */
#define CRC_CR_POLYSIZE_1                   (0x2UL << CRC_CR_POLYSIZE_Pos)          /*!< 0x00000010 */
#define CRC_CR_REV_IN_Pos                   (5U)
#define CRC_CR_REV_IN_Msk                   (0x3UL << CRC_CR_REV_IN_Pos)            /*!< 0x00000060 */
#define CRC_CR_REV_IN                       CRC_CR_REV_IN_Msk                       /*!< REV_IN Reverse Input Data bits */
#define CRC_CR_REV_IN_0                     (0x1UL << CRC_CR_REV_IN_Pos)            /*!< 0x00000020 */
#define CRC_CR_REV_IN_1                     (0x2UL << CRC_CR_REV_IN_Pos)            /*!< 0x00000040 */
#define CRC_CR_REV_OUT_Pos                  (7U)
#define CRC_CR_REV_OUT_Msk                  (0x1UL << CRC_CR_REV_OUT_Pos)           /*!< 0x00000080 */
#define CRC_CR_REV_OUT                      CRC_CR_REV_OUT_Msk                      /*!< REV_OUT Reverse Output Data bits */

/*******************  Bit definition for CRC_INIT register  *******************/
#define CRC_INIT_INIT_Pos                   (0U)
#define CRC_INIT_INIT_Msk                   (0xFFFFFFFFUL << CRC_INIT_INIT_Pos)     /*!< 0xFFFFFFFF */
#define CRC_INIT_INIT                       CRC_INIT_INIT_Msk                       /*!< Initial CRC value bits */

/*******************  Bit definition for CRC_POL register  ********************/
#define CRC_POL_POL_Pos                     (0U)
#define CRC_POL_POL_Msk                     (0xFFFFFFFFUL << CRC_POL_POL_Pos)       /*!< 0xFFFFFFFF */
#define CRC_POL_POL                         CRC_POL_POL_Msk                         /*!< Coefficients of the polynomial */
```

And so we can make our RMW even more readable.

```c
// Read.
uint32_t tmp = CRC->CR;

// Modify.
tmp = (tmp & ~CRC_CR_POLYSIZE_Msk) | (0b10 << CRC_CR_POLYSIZE_Pos);

// Write.
CRC->CR = tmp;
```

And as a one-liner:

```c
CRC->CR = (CRC->CR & ~CRC_CR_POLYSIZE_Msk) | (0b10 << CRC_CR_POLYSIZE_Pos);
```

This seems straight-foward,
but let's now talk about some things
that makes doing RMWs correctly quite cruical
outside out of just avoiding typos.





# RMW Subtleties.

It's _**very naive**_ to skip the masking step of the RMW.

```c
CRC->CR |= 0b10 << CRC_CR_POLYSIZE_Pos;
```

If `POLYSIZE` was originally `0b01`,
then the above RMW would actually set `POLYSIZE` to `0b11`!

You cannot always guarantee that a field is zero
even if it's zero-initialized on reset
(e.g. the bootloader might've modified it),
so _**masking is a necessary part of doing any RMW**_.

Another _**very, very naive**_ thing to do is
to split the bitwise `&` and bitwise `|` operations
into two separate RMWs.
```c
CRC->CR &=        ~CRC_CR_POLYSIZE_Msk;
CRC->CR |= 0b10 << CRC_CR_POLYSIZE_Pos;
```

The ideal sequence of events would be this:

1. You load `CRC->CR` into `tmp`.
2. You clear `POLYSIZE` in `tmp`.
3. You store `tmp` back into `CRC->CR`.
4. You load `CRC->CR` into `tmp` again.
2. You bitwise-`|` on `POLYSIZE` in `tmp`.
3. You store `tmp` back into `CRC->CR`.


But because reads and writes to registers
are _**volatile**_ operations,
the following could happen:

1. You load `CRC->CR` into `tmp`.
2. You clear `POLYSIZE` in `tmp`.
3. You store `tmp` back into `CRC->CR`.
4. :warning: _**The microcontroller sees that `POLYSIZE` is zero, and it begins launching nukes.**_
5. You load `CRC->CR` into `tmp` again.
6. You bitwise-`|` on `POLYSIZE` in `tmp`.
7. You store `tmp` back into `CRC->CR`.

Or maybe:

1. You load `CRC->CR` into `tmp`.
2. You clear `POLYSIZE` in `tmp`.
3. You store `tmp` back into `CRC->CR`.
4. :warning: _**The microcontroller sees that `CRC->CR` was written to, so it launches a nuke.**_
5. You load `CRC->CR` into `tmp` again.
6. You bitwise-`|` on `POLYSIZE` in `tmp`.
7. You store `tmp` back into `CRC->CR`.
8. :warning: _**The microcontroller sees that `CRC->CR` was written to, so it launches another nuke.**_

The register could also end up in a corrupt state:

1. You load `CRC->CR` into `tmp`.
2. You clear `POLYSIZE` in `tmp`.
3. You store `tmp` back into `CRC->CR`.
4. :warning: _**An interrupt occured and `POLYSIZE` is now set to something else.**_
5. You load `CRC->CR` into `tmp` again.
6. You bitwise-`|` on `POLYSIZE` in `tmp` (and this corrupts `POLYSIZE`).
7. You store `tmp` back into `CRC->CR` (and this corrupts `CRC->CR`).

As a blanket statement,
it is crucial to _**do as few RMWs as possible**_,
and this also applies to when we're modifying multiple fields of the same register.

```c
CRC->CR = (CRC->CR & ~CRC_CR_REV_OUT_Msk ) | (false << CRC_CR_REV_OUT_Pos );
CRC->CR = (CRC->CR & ~CRC_CR_REV_IN_Msk  ) | (0b00  << CRC_CR_REV_IN_Pos  );
CRC->CR = (CRC->CR & ~CRC_CR_POLYSIZE_Msk) | (0b10  << CRC_CR_POLYSIZE_Pos);
```

Of course,
it really doesn't matter most of the time,
but that's also why I said *blanket statement*.
It's hard to verify when it _**does matter**_ versus when it actually _**doesn't**_.
If we just had a solution to ensure that RMWs are always done The Right Way,
then this problem mostly goes away.

More importantly,
whatever the solution may be,
_**it must be convenient to use**_;
if it's clunky,
programmers would be less inclined to put it into use,
killing its adoption.





# Simplest Solution.

We can define a macro and use it like so:

```c
#define CLEAR_AND_SET(REGISTER, FIELD, VALUE) (       \
        ( (REGISTER)  & ~FIELD##_Msk)               | \
        (((VALUE   ) <<  FIELD##_Pos) & FIELD##_Msk)  \
    )

CRC->CR =
    CLEAR_AND_SET(CLEAR_AND_SET(CLEAR_AND_SET(
        CRC->CR        ,
        CRC_CR_REV_OUT , false),
        CRC_CR_REV_IN  , 0b00 ),
        CRC_CR_POLYSIZE, 0b10 );
```

> [!NOTE]
> Since we are moving away from doing explicit bitwise operations,
> we might as well do an extra bitwise-`&` to ensure
> that we won't accidentally clobber other fields
> when `VALUE` is larger than the actual size of `FIELD`.

The `CLEAR_AND_SET` macro is simple, but unfortunately still makes RMWs error-prone.

First of all, we still have the same opportunity for typos:

```c
CRC->CR =
    CLEAR_AND_SET(CLEAR_AND_SET(CLEAR_AND_SET(
        CRC->DR        , // Wrong register!
        CRC_CR_REV_OUT , false),
        CRC_CR_REV_IN  , 0b00 ),
        CRC_CR_POLYSIZE, 0b10 );
```

And second, it's clunky;
the amount of invocations to `CLEAR_AND_SET`
is determined by the amount of fields we're intending to modify.

```c
CRC->CR =
    CLEAR_AND_SET(
        CRC->CR        ,
        CRC_CR_POLYSIZE, 0b10 );

CRC->CR =
    CLEAR_AND_SET(CLEAR_AND_SET(
        CRC->CR        ,
        CRC_CR_REV_IN  , 0b00 ),
        CRC_CR_POLYSIZE, 0b10 );

CRC->CR =
    CLEAR_AND_SET(CLEAR_AND_SET(CLEAR_AND_SET(
        CRC->CR        ,
        CRC_CR_REV_OUT , false),
        CRC_CR_REV_IN  , 0b00 ),
        CRC_CR_POLYSIZE, 0b10 );
```

To address these shortcomings,
we're going to need a preprocessor hack.





# Macro Map.

The C-preprocessor doesn't have a built-in way
to apply a macro over a variable amount of terms,
but there are several ways to nonetheless achieve the same effect.

The implementation I'll be using is as described by [David Mazières](https://www.scs.stanford.edu/%7Edm/blog/va-opt.html)
where we rely on `__VA_OPT__` to recursively invoke a macro.

```c
#define _PARENTHESES                     ()
#define _EXPAND_0(...)                   _EXPAND_1(_EXPAND_1(_EXPAND_1(__VA_ARGS__)))
#define _EXPAND_1(...)                   _EXPAND_2(_EXPAND_2(_EXPAND_2(__VA_ARGS__)))
#define _EXPAND_2(...)                   __VA_ARGS__
#define _MAP_APPLY(FUNCTION, VALUE, ...) FUNCTION(VALUE) __VA_OPT__(_MAP_APPLY_INDIRECT _PARENTHESES (FUNCTION, __VA_ARGS__))
#define _MAP_APPLY_INDIRECT()            _MAP_APPLY
#define _MAP(FUNCTION, ...)              __VA_OPT__(_EXPAND_0(_MAP_APPLY(FUNCTION, __VA_ARGS__)))
```

Here's an example of it in action.
[:link:](https://godbolt.org/z/YM3vcMhKe)

```c
#define PRINT_EACH(NAME) puts(NAME);

_MAP(PRINT_EACH,
    "Ralph"  ,
    "Phuc"   ,
    "Katelyn",
    "Toroto" ,
)
```
```c
puts("Ralph");
puts("Phuc");
puts("Katelyn");
puts("Toroto");
```

A very nice detail with how `_MAP` is defined here is
that we can have a trailing comma
and it won't affect the expansion at all.
Likewise,
if we pass no elements,
then `_MAP` will expand into nothing.

> [!WARNING]
> As written above,
> the maximum amount of terms that can be mapped over is 14.
> If `_MAP` receives more than that,
> then the rest of the terms end up not having the macro applied
> and compiler errors ensues.
>
> Nonetheless, I've found 14 to be more than enough.

> [!TIP]
> If you find yourself needing more terms,
> it's easy to extend the `_EXPAND_n` macros to hundreds of terms.
> 
> ```c
> #define _EXPAND_0(...) _EXPAND_1(_EXPAND_1(_EXPAND_1(_EXPAND_1(_EXPAND_1(_EXPAND_1(__VA_ARGS__))))))
> #define _EXPAND_1(...) _EXPAND_2(_EXPAND_2(_EXPAND_2(_EXPAND_2(_EXPAND_2(_EXPAND_2(__VA_ARGS__))))))
> #define _EXPAND_2(...) _EXPAND_3(_EXPAND_3(_EXPAND_3(_EXPAND_3(_EXPAND_3(_EXPAND_3(__VA_ARGS__))))))
> #define _EXPAND_3(...) _EXPAND_4(_EXPAND_4(_EXPAND_4(_EXPAND_4(_EXPAND_4(_EXPAND_4(__VA_ARGS__))))))
> #define _EXPAND_4(...) __VA_ARGS__
> ```
>
> Find the pattern and repeat.

> [!IMPORTANT]
> `__VA_OPT__` was only introduced in C23 and C++20,
> which makes this implementation of `_MAP` a no-go if
> if you're on a codebase that works with a much older standard.
> Nonetheless, there are other ways to achieve [similar results](https://github.com/swansontec/map-macro/blob/master/map.h),
> but they will be much more verbose.





# Modifying `_MAP`.

There are several tweaks we need to make to the `_MAP` macro
before we can actually use it.

First,
`FUNCTION` currently only takes a single parameter,
that parameter being each term that was passed to `_MAP`.
However,
we're going to need to be able to pass an one additional argument to `_MAP`
that then gets passed onto every invocation of `FUNCTION`.
This additional argument we'll call `SHARED`.

```c
#define _PARENTHESES                             ()
#define _EXPAND_0(...)                           _EXPAND_1(_EXPAND_1(_EXPAND_1(__VA_ARGS__)))
#define _EXPAND_1(...)                           _EXPAND_2(_EXPAND_2(_EXPAND_2(__VA_ARGS__)))
#define _EXPAND_2(...)                           __VA_ARGS__
#define _MAP_APPLY(FUNCTION, SHARED, VALUE, ...) FUNCTION(SHARED, VALUE) __VA_OPT__(_MAP_APPLY_INDIRECT _PARENTHESES (FUNCTION, SHARED, __VA_ARGS__))
#define _MAP_APPLY_INDIRECT()                    _MAP_APPLY
#define _MAP(FUNCTION, SHARED, ...)              __VA_OPT__(_EXPAND_0(_MAP_APPLY(FUNCTION, SHARED, __VA_ARGS__)))
```

Here's it is in action.
[:link:](https://godbolt.org/z/ranrxbEjf)

```c
#define PRINT_EACH(PREFIX, NAME) puts(PREFIX NAME);

_MAP(PRINT_EACH,
    "Name: " ,
    "Ralph"  ,
    "Phuc"   ,
    "Katelyn",
    "Toroto" ,
)
```
```c
puts("Name: " "Ralph"  );
puts("Name: " "Phuc"   );
puts("Name: " "Katelyn");
puts("Name: " "Toroto" );
```

The second modification we'll need is
to have `_MAP` apply `FUNCTION` on two arguments at a time
rather than on each one individually.

```c
#define _PARENTHESES                                     ()
#define _EXPAND_0(...)                                   _EXPAND_1(_EXPAND_1(_EXPAND_1(__VA_ARGS__)))
#define _EXPAND_1(...)                                   _EXPAND_2(_EXPAND_2(_EXPAND_2(__VA_ARGS__)))
#define _EXPAND_2(...)                                   __VA_ARGS__
#define _MAP_APPLY(FUNCTION, SHARED, FIRST, SECOND, ...) FUNCTION(SHARED, FIRST, SECOND) __VA_OPT__(_MAP_APPLY_INDIRECT _PARENTHESES (FUNCTION, SHARED, __VA_ARGS__))
#define _MAP_APPLY_INDIRECT()                            _MAP_APPLY
#define _MAP(FUNCTION, SHARED, ...)                      __VA_OPT__(_EXPAND_0(_MAP_APPLY(FUNCTION, SHARED, __VA_ARGS__)))
```

Here it is in action.
[:link:](https://godbolt.org/z/hr8M76Yo6)

```c
#define PRINT_EACH(PREFIX, FIRST_NAME, LAST_NAME) puts(PREFIX LAST_NAME ", " FIRST_NAME);

_MAP(PRINT_EACH,
    "Name: " ,
    "Ralph"  , "Manchester",
    "Phuc"   , "Doan"      ,
    "Katelyn", "Cowley"    ,
    "Toroto" , "Neighbor"  ,
)
```
```c
puts("Name: "   "Manchester"   ", "   "Ralph"  );
puts("Name: "   "Doan"         ", "   "Phuc"   );
puts("Name: "   "Cowley"       ", "   "Katelyn");
puts("Name: "   "Neighbor"     ", "   "Toroto" );
```

Let's now see why we needed these modifications of `_MAP`.





# Using `_MAP`.

With our modified definition of `_MAP`,
we can now create a bitmask
and shift values into position easily.
[:link:](https://godbolt.org/z/vhEfx3dPv)

```c
#define _MAKE_BITMASK(PERIPHERAL_REGISTER, FIELD, VALUE) \
    | PERIPHERAL_REGISTER##_##FIELD##_##Msk

#define _SHIFT_INTO_POSITION(PERIPHERAL_REGISTER, FIELD, VALUE) \
    | (((VALUE) << PERIPHERAL_REGISTER##_##FIELD##_##Pos) & PERIPHERAL_REGISTER##_##FIELD##_##Msk)

~(0 _MAP(_MAKE_BITMASK,
    CRC_CR  ,
    REV_OUT , false,
    REV_IN  , 0b00 ,
    POLYSIZE, 0b10 ,
))

(0 _MAP(_SHIFT_INTO_POSITION,
    CRC_CR  ,
    REV_OUT , false,
    REV_IN  , 0b00 ,
    POLYSIZE, 0b10 ,
))
```
```c
~(0 | CRC_CR_REV_OUT_Msk | CRC_CR_REV_IN_Msk | CRC_CR_POLYSIZE_Msk)

(0 | (((0b10) << CRC_CR_REV_OUT_Pos ) & CRC_CR_REV_OUT_Msk )
   | (((0b11) << CRC_CR_REV_IN_Pos  ) & CRC_CR_REV_IN_Msk  )
   | (((123 ) << CRC_CR_POLYSIZE_Pos) & CRC_CR_POLYSIZE_Msk)
)
```

By combining these two macros,
we can get our `CMSIS_SET` macro.

```c
#define CMSIS_SET(PERIPHERAL, REGISTER, ...) (                                                         \
        PERIPHERAL->REGISTER =                                                                         \
      ( PERIPHERAL->REGISTER & ~(0 _MAP(_MAKE_BITMASK       , PERIPHERAL##_##REGISTER, __VA_ARGS__)) ) \
                             |  (0 _MAP(_SHIFT_INTO_POSITION, PERIPHERAL##_##REGISTER, __VA_ARGS__)) )

CMSIS_SET(
    CRC     , CR  ,
    REV_OUT , 0b10,
    REV_IN  , 0b11,
    POLYSIZE, 123 ,
);
```
```c
(CRC->CR = (
    (CRC->CR & ~(0 | CRC_CR_REV_OUT_Msk
                   | CRC_CR_REV_IN_Msk
                   | CRC_CR_POLYSIZE_Msk
           )) | (0 | (((0b10) << CRC_CR_REV_OUT_Pos ) & CRC_CR_REV_OUT_Msk )
                   | (((0b11) << CRC_CR_REV_IN_Pos  ) & CRC_CR_REV_IN_Msk  )
                   | (((123 ) << CRC_CR_POLYSIZE_Pos) & CRC_CR_POLYSIZE_Msk))
));
```

We now have a macro that is
_**guaranteed to expand to a single RMW and is essentially typo-proof!**_
With this,
we can catch entire classes of bugs at compile time,
like mismatches in the loaded and stored register
or usage of non-existent register fields.

Best of all,
it is *very convenient to use*.
Modifying more fields of the same register
is just a matter of adding another row
of field-value arguments to `CMSIS_SET`.

However,
there are actually several issues
with `CMSIS_SET` as it stands right now,
but before we get to those issues,
let's look at the next tool we need.





# The `##` operator and `CONCAT`.

The `##` operator welds two tokens into one token.

```c
#define MY_INT_TYPE(SIZE)    int##SIZE##_t

MY_INT_TYPE(16)
MY_INT_TYPE(32)
MY_INT_TYPE(64)
```
```c
int16_t
int32_t
int64_t
```

For `MY_INT_TYPE`, there are three tokens: `int`, `SIZE`, and `_t`.

For the macro call `MY_INT_TYPE(32)`, this becomes `int`, `32`, and `_t`.

All joined together this becomes `int32_t`.

However, the thing to note with the `##` operator is that it performs _**concatenation 
before any macros are expanded**_.


```c
#define MY_INT_TYPE(SIZE)    int##SIZE##_t
#define THIRTY_TWO           32

MY_INT_TYPE(32)
MY_INT_TYPE(THIRTY_TWO)
```
```c
int32_t
intTHIRTY_TWO_t
```

The only reason why `MY_INT_TYPE(32)` worked is because `SIZE` is not actually a macro,
but rather an argument to a macro, so any instance of `SIZE` has already been replaced by `32` by then.

The way to fix this is to use _**indirection**_.

```c
#define CONCAT_(LEFT, RIGHT)    LEFT##RIGHT
#define CONCAT(L, R)            CONCAT_(L, R)

#define MY_INT_TYPE(SIZE)       CONCAT(CONCAT(int, SIZE), _t)
#define THIRTY_TWO              32

MY_INT_TYPE(THIRTY_TWO)    // CONCAT(CONCAT(int, THIRTY_TWO), _t)
                           // CONCAT(CONCAT(int, 32        ), _t)
                           // CONCAT(       int##32         , _t)
                           // CONCAT(       int32           , _t)
                           //               int32##_t
                           //               int32_t
```

It should be noted that `##` still has its uses;
in particular,
it's useful when you _**don't**_ want a macro
to be expanded before concatenation.





# CMSIS Patches.

The issue with `CMSIS_SET` as it is defined right now is that
a given `PERIPHERAL` does not mean there is
a `PERIPHERAL##_##REGISTER##_Pos` macro defined by the CMSIS device header.

Consider the following example:

```c
CMSIS_SET(
    SPI3   , CFG1 ,
    CRCEN  , true , // Enable CRC calculations.
    CRCSIZE, 8 - 1, // Amount of bits in CRC; note that we're using the default CRC-8/SMBUS.
    DSIZE  , 8 - 1, // Amount of bits in a single chunk of data.
    FTHLV  , 1 - 1, // Amount of chunks of data that the FIFO considers as a packet.
);
```
```c
(SPI3->CFG1 = (
    (SPI3->CFG1 & ~(0 | SPI3_CFG1_CRCEN_Msk
                      | SPI3_CFG1_CRCSIZE_Msk
                      | SPI3_CFG1_DSIZE_Msk
                      | SPI3_CFG1_FTHLV_Msk
              )) | (0 | (((true ) << SPI3_CFG1_CRCEN_Pos  ) & SPI3_CFG1_CRCEN_Msk  )
                      | (((8 - 1) << SPI3_CFG1_CRCSIZE_Pos) & SPI3_CFG1_CRCSIZE_Msk)
                      | (((8 - 1) << SPI3_CFG1_DSIZE_Pos  ) & SPI3_CFG1_DSIZE_Msk  )
                      | (((1 - 1) << SPI3_CFG1_FTHLV_Pos  ) & SPI3_CFG1_FTHLV_Msk  ))
));
```

The issue here is that `SPI3_CFG1_CRCEN_Msk`
-- and all the other macros too --
are not defined in the CMSIS device header.
Instead,
it is macros like `SPI_CFG1_CRCEN_Msk` that are defined,
the difference being that there's no numeric suffix after `SPI`.

The rationale here makes sense;
all the SPI peripherals are the same more-or-less
when it comes to their registers,
so no need to bloat the CMSIS device header
with identical definitions.

But of course,
this is then a bit problematic for us.

A dumb solution is to just manually define the missing macros.

```c
#define SPI3_CFG1_CRCEN_Msk   SPI_CFG1_CRCEN_Msk
#define SPI3_CFG1_CRCEN_Pos   SPI_CFG1_CRCEN_Pos
#define SPI3_CFG1_CRCSIZE_Msk SPI_CFG1_CRCSIZE_Msk
#define SPI3_CFG1_CRCSIZE_Pos SPI_CFG1_CRCSIZE_Pos
#define SPI3_CFG1_DSIZE_Msk   SPI_CFG1_DSIZE_Msk
#define SPI3_CFG1_DSIZE_Pos   SPI_CFG1_DSIZE_Pos
#define SPI3_CFG1_FTHLV_Msk   SPI_CFG1_FTHLV_Msk
#define SPI3_CFG1_FTHLV_Pos   SPI_CFG1_FTHLV_Msk
```

But this is tedious and error prone.

A better solution is to instead do this:

```c
#define SPI3_ SPI_
```

With a single macro,
we can map `SPI3_` into the numerically suffix-less version that is `SPI_`.
We take put this macro into effect by using `CONCAT`
where `PERIPHERAL##_` will expand into the suffix-less version.

```c
#define CMSIS_SET(PERIPHERAL, REGISTER, ...) (                                                                 \
        PERIPHERAL->REGISTER =                                                                                 \
      ( PERIPHERAL->REGISTER & ~(0 _MAP(_MAKE_BITMASK       , CONCAT(PERIPHERAL##_, REGISTER), __VA_ARGS__)) ) \
                             |  (0 _MAP(_SHIFT_INTO_POSITION, CONCAT(PERIPHERAL##_, REGISTER), __VA_ARGS__)) )

CMSIS_SET(
    SPI3   , CFG1 ,
    CRCEN  , true , // Enable CRC calculations.
    CRCSIZE, 8 - 1, // Amount of bits in CRC; note that we're using the default CRC-8/SMBUS.
    DSIZE  , 8 - 1, // Amount of bits in a single chunk of data.
    FTHLV  , 1 - 1, // Amount of chunks of data that the FIFO considers as a packet.
);
```
```c
(SPI3->CFG1 = (
    (SPI3->CFG1 & ~(0 | SPI_CFG1_CRCEN_Msk
                      | SPI_CFG1_CRCSIZE_Msk
                      | SPI_CFG1_DSIZE_Msk
                      | SPI_CFG1_FTHLV_Msk
              )) | (0 | (((true ) << SPI_CFG1_CRCEN_Pos  ) & SPI_CFG1_CRCEN_Msk  )
                      | (((8 - 1) << SPI_CFG1_CRCSIZE_Pos) & SPI_CFG1_CRCSIZE_Msk)
                      | (((8 - 1) << SPI_CFG1_DSIZE_Pos  ) & SPI_CFG1_DSIZE_Msk  )
                      | (((1 - 1) << SPI_CFG1_FTHLV_Pos  ) & SPI_CFG1_FTHLV_Msk  ))
));
```

My favorite part of this trick is that
if the suffix-less version of `PERIPHERAL` is not defined
(because there isn't a suffix anyways)
then ``PERIPHERAL##_` will just be "a regular concatenation".

This means that our earlier example with `CRC->CR` still works,
and extending the `CMSIS_SET` macro to work
with other suffixed peripherals is just as easy as making another macro patch.

```c
// ...

#define SPI1_ SPI_
#define SPI2_ SPI_
#define SPI3_ SPI_
#define SPI4_ SPI_
#define SPI5_ SPI_

// ...

#define I2C1_ I2C_
#define I2C2_ I2C_
#define I2C3_ I2C_
#define I2C4_ I2C_
#define I2C5_ I2C_

// ...

#define SDMMC1_ SDMMC_
#define SDMMC2_ SDMMC_

// ...
```

This strategy of appending an underscore to the token
and seeing if it expands into something else
can also be applied to `FIELD`s.

This is done for whenever there's a mismatch between the CMSIS device header and the reference manual.

```c
```




















```
#define _MAKE_BITMASK(PERIPHERAL_REGISTER, FIELD, VALUE)      | PERIPHERAL_REGISTER##_##FIELD##_##Msk
#define _SHIFT_INTO_POSITION(PERIPHERAL_REGISTER, FIELD, VALUE) | (((VALUE) << PERIPHERAL_REGISTER##_##FIELD##_##Pos) & PERIPHERAL_REGISTER##_##FIELD##_##Msk)
#define CMSIS_SET(PERIPHERAL, REGISTER, ...) (                                                               \
        PERIPHERAL->REGISTER =                                                                               \
      ( PERIPHERAL->REGISTER & ~(0 _MAP(_MAKE_BITMASK     , CONCAT(PERIPHERAL##_, REGISTER), __VA_ARGS__)) ) \
                             |  (0 _MAP(_SHIFT_INTO_POSITION, CONCAT(PERIPHERAL##_, REGISTER), __VA_ARGS__)) )

#define USART1_ USART_
#define USART2_ USART_
#define USART3_ USART_

CMSIS_SET(
    USART3 , PLL1CFGR,
    PLL1RGE, 0b10    ,
    PLL1SRC, 0b11    ,
    PLL1M  , 123     ,
)
```

# Simplier Patches.

```
#define _MAKE_BITMASK(PERIPHERAL_REGISTER, FIELD, VALUE)      | PERIPHERAL_REGISTER##_##FIELD##_##Msk
#define _SHIFT_INTO_POSITION(PERIPHERAL_REGISTER, FIELD, VALUE) | (((VALUE) << PERIPHERAL_REGISTER##_##FIELD##_##Pos) & PERIPHERAL_REGISTER##_##FIELD##_##Msk)
#define CMSIS_SET(PERIPHERAL, REGISTER, ...) (                                                               \
        PERIPHERAL->REGISTER =                                                                               \
      ( PERIPHERAL->REGISTER & ~(0 _MAP(_MAKE_BITMASK     , CONCAT(PERIPHERAL##_, REGISTER), __VA_ARGS__)) ) \
                             |  (0 _MAP(_SHIFT_INTO_POSITION, CONCAT(PERIPHERAL##_, REGISTER), __VA_ARGS__)) )

#define USART1_ USART_
#define USART2_ USART_
#define USART3_ USART_

CMSIS_SET(
    USART3 , PLL1CFGR,
    PLL1RGE, 0b10    ,
    PLL1SRC, 0b11    ,
    PLL1M  , 123     ,
)
```