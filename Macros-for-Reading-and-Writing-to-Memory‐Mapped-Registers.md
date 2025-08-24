# The Point.

Microcontrollers have registers
that need to be configured
so that peripherals operate
as the programmer intended.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/33ff0de9-0574-4f5f-887e-11f46c81af38" width="600px"></kbd></p>&nbsp;

Because registers can contain many fields
-- each for a specific purpose --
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
//   vv         vv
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
that can make this whole process of modifying registers practically typo-free.
[:link:](https://gist.github.com/PhucXDoan/414f862b7a2f446acf2ebaafabf6d8d7)

```c
CMSIS_SET(
    CRC     , CR   ,
    REV_OUT , false, // Don't reverse the output bits.
    REV_IN  , 0b00 , // Don't reverse the input bits.
    POLYSIZE, 0b10 , // 8-bit polynomial.
);
```

The full glory of macro definitions are as so:

```c
#define _PARENTHESES                                 ()
#define _EXPAND_0(...)                               _EXPAND_1(_EXPAND_1(_EXPAND_1(__VA_ARGS__)))
#define _EXPAND_1(...)                               _EXPAND_2(_EXPAND_2(_EXPAND_2(__VA_ARGS__)))
#define _EXPAND_2(...)                               __VA_ARGS__
#define _MAP__(FUNCTION, SHARED, FIRST, SECOND, ...) FUNCTION(SHARED, FIRST, SECOND) __VA_OPT__(_MAP_ _PARENTHESES (FUNCTION, SHARED, __VA_ARGS__))
#define _MAP_()                                      _MAP__
#define _MAP(FUNCTION, PERIPHERAL_REGISTER, ...)     __VA_OPT__(_EXPAND_0(_MAP__(FUNCTION, PERIPHERAL_REGISTER, __VA_ARGS__)))

#define _GET_POS(PERIPHERAL_REGISTER, FIELD)         CONCAT(CONCAT(PERIPHERAL_REGISTER##_, FIELD##_), Pos)
#define _GET_MSK(PERIPHERAL_REGISTER, FIELD)         CONCAT(CONCAT(PERIPHERAL_REGISTER##_, FIELD##_), Msk)

#define _CLEAR_BITS(PERIPHERAL_REGISTER, FIELD, VALUE) \
    & ~_GET_MSK(PERIPHERAL_REGISTER, FIELD)

#define _SET_BITS(PERIPHERAL_REGISTER, FIELD, VALUE)     \
    | (((VALUE) << _GET_POS(PERIPHERAL_REGISTER, FIELD)) \
                 & _GET_MSK(PERIPHERAL_REGISTER, FIELD))

#define CMSIS_READ(PERIPHERAL_REGISTER, VARIABLE, FIELD)         \
    ((u32) (((VARIABLE) & _GET_MSK(PERIPHERAL_REGISTER, FIELD))  \
                       >> _GET_POS(PERIPHERAL_REGISTER, FIELD)))

#define CMSIS_WRITE(PERIPHERAL_REGISTER, VARIABLE, ...)                       \
    ((void) ((VARIABLE) =                                                     \
            ((VARIABLE) _MAP(_CLEAR_BITS, PERIPHERAL_REGISTER, __VA_ARGS__))  \
                        _MAP(_SET_BITS  , PERIPHERAL_REGISTER, __VA_ARGS__)))

#define CMSIS_SET(PERIPHERAL, REGISTER, ...)                  CMSIS_WRITE(CONCAT(PERIPHERAL##_, REGISTER), PERIPHERAL->REGISTER, __VA_ARGS__)
#define CMSIS_GET(PERIPHERAL, REGISTER, FIELD)                CMSIS_READ (CONCAT(PERIPHERAL##_, REGISTER), PERIPHERAL->REGISTER, FIELD      )
#define CMSIS_GET_FROM(VARIABLE, PERIPHERAL, REGISTER, FIELD) CMSIS_READ (CONCAT(PERIPHERAL##_, REGISTER), VARIABLE            , FIELD      )
```

Before we dig more into how these macros work,
let's go over some context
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
is the field `POLYSIZE` (as in *"Polynomial size"*).
<p align="center"><kbd><img src="https://github.com/user-attachments/assets/b6f048fa-d7e6-4256-88c2-32dea75afaf5" width="600px"></kbd></p>&nbsp;

2. The entire 32-bit value located at the address `0x50023008`
is called the `CR` register (as in *"Control Register"*).
The reference manual states that this register has an offset of `0x08`.
<p align="center"><kbd><img src="https://github.com/user-attachments/assets/e68731c8-51e2-4be1-a7b2-ed6380a8d79e" width="600px"></kbd></p>

3. The `CR` register is part of the peripheral
called `CRC` (as in *"Cyclic Redundancy Check"*).
The reference manual states that this peripheral
can be found starting at address `0x50023000`.
<p align="center"><kbd><img src="https://github.com/user-attachments/assets/ffe4a2bd-c52b-46c1-840e-bac38a7f195e" width="600px"></kbd></p>&nbsp;

Therefore `0x50023000 + 0x08 = 0x50023008`.

But it's obviously absurd to remember all of this,
so one of the things that can be done
is to declare structures that group these registers together
and assign them names
so that they can be found easily within the reference manual.

Luckily,
this has already been done for us through a standard called CMSIS
where ST (the company that made the STM32H533RET6)
will provide a device header that'll have all of these definitions.
[:link:](https://github.com/STMicroelectronics/cmsis-device-h5/blob/5273b8f134ba65f5b8174c4141b711b5c0d295b2/Include/stm32h533xx.h#L233C1-L245C15)

```c
#define PERIPH_BASE_S     (0x50000000UL) /*!< Peripheral secure base address */
#define AHB1PERIPH_BASE_S (PERIPH_BASE_S + 0x00020000UL)
#define CRC_BASE_S        (AHB1PERIPH_BASE_S + 0x03000UL)
#define CRC_S             ((CRC_TypeDef *) CRC_BASE_S)
#define CRC               CRC_S

/**
  * @brief CRC calculation unit
  */
typedef struct
{
  __IO uint32_t DR;             /*!< CRC Data register,             Address offset: 0x00 */
  __IO uint32_t IDR;            /*!< CRC Independent data register, Address offset: 0x04 */
  __IO uint32_t CR;             /*!< CRC Control register,          Address offset: 0x08 */
       uint32_t RESERVED2;      /*!< Reserved,                      0x0C */
  __IO uint32_t INIT;           /*!< Initial CRC value register,    Address offset: 0x10 */
  __IO uint32_t POL;            /*!< CRC polynomial register,       Address offset: 0x14 */
} CRC_TypeDef;
```

We can then slightly simplify our RMW.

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
for the starting bit position and the bitmask needed;
this is done for every register field of every peripheral supported by the STM32H533RET6.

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
that makes doing RMWs _**correctly**_
very critical outside out of just avoiding typos.





# RMW Subtleties.

_**It's very naive to skip the masking step of the RMW**_.

```c
CRC->CR |= 0b10 << CRC_CR_POLYSIZE_Pos;
```

If `POLYSIZE` was originally `0b01`,
then the above RMW would actually set `POLYSIZE` to `0b11`!

You cannot always guarantee that a field is zero
even if it's zero-initialized on reset
(because the bootloader might've modified it for instance),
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
this really doesn't matter most of the time,
but that's also why I said *blanket statement*.
It's hard to verify when it _**does matter**_ versus when it actually _**doesn't**_.
If we just had a solution to ensure that RMWs are always done "The Right Way",
then this problem goes away entirely.

More importantly,
whatever the solution may be,
_**it must be convenient to use**_;
if it's clunky,
programmers would be less inclined to put it into use,
killing its adoption.





# Simplest Solution.

We can define a macro and use it like so:

```c
#define CLEAR_AND_SET(TMP, PERIPHERAL_REGISTER_FIELD, VALUE)                           \
    (((TMP  )  & ~PERIPHERAL_REGISTER_FIELD##_Msk) |                                   \
    (((VALUE) <<  PERIPHERAL_REGISTER_FIELD##_Pos) & PERIPHERAL_REGISTER_FIELD##_Msk))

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
> when `VALUE` is larger than the actual size of `PERIPHERAL_REGISTER_FIELD##_Msk`.

The `CLEAR_AND_SET` macro is simple
-- and so it has found itself home in many codebases --
but unfortunately it still makes RMWs error-prone.

First of all, we still have the same opportunity for typos:

```c
CRC->CR =
    CLEAR_AND_SET(CLEAR_AND_SET(CLEAR_AND_SET(
        CRC->DR        , // Wrong register!
        CRC_CR_REV_OUT , false),
        CRC_CR_REV_IN  , 0b00 ),
        CRC_CR_POLYSIZE, 0b10 );
```

And second, it's clunky!

The amount of invocations to `CLEAR_AND_SET`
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
we're going to need some preprocessor hacks.





# Macro Map.

The C-preprocessor doesn't have a built-in way
to apply a macro over a variable amount of terms,
but there are several ways to nonetheless achieve the same effect.

The implementation I'll be using is as described by David Mazières
where we rely on `__VA_OPT__` to recursively invoke a macro.
[:link:](https://www.scs.stanford.edu/%7Edm/blog/va-opt.html)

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
> and compiler errors ensue.
>
> Nonetheless,
> I've found 14 to be more than enough
> for our purposes here.

> [!TIP]
> If you find yourself needing more terms,
> it's easy to extend the `_EXPAND_x` macros to hundreds of terms.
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
#define _MAP_APPLY(FUNCTION, SHARED, VALUE, ...) \
    FUNCTION(SHARED, VALUE) __VA_OPT__(_MAP_APPLY_INDIRECT _PARENTHESES (FUNCTION, SHARED, __VA_ARGS__))

#define _MAP(FUNCTION, SHARED, ...) \
    __VA_OPT__(_EXPAND_0(_MAP_APPLY(FUNCTION, SHARED, __VA_ARGS__)))
```

Here's how it might be used.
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
#define _MAP_APPLY(FUNCTION, SHARED, FIRST, SECOND, ...) \
    FUNCTION(SHARED, FIRST, SECOND) __VA_OPT__(_MAP_APPLY_INDIRECT _PARENTHESES (FUNCTION, SHARED, __VA_ARGS__))
```

Here it is in the works.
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
we can now create bitmasks
and shift values into position easily.
[:link:](https://godbolt.org/z/9nqTWdqxK)

```c
#define _CLEAR_BITS(PERIPHERAL_REGISTER, FIELD, VALUE) \
    & ~PERIPHERAL_REGISTER##_##FIELD##_##Msk

#define _SET_BITS(PERIPHERAL_REGISTER, FIELD, VALUE)      \
    | (((VALUE) << PERIPHERAL_REGISTER##_##FIELD##_##Pos) \
                 & PERIPHERAL_REGISTER##_##FIELD##_##Msk)

(tmp _MAP(_CLEAR_BITS,
    CRC_CR  ,
    REV_OUT , false,
    REV_IN  , 0b00 ,
    POLYSIZE, 0b10 ,
));

(tmp _MAP(_SET_BITS,
    CRC_CR  ,
    REV_OUT , false,
    REV_IN  , 0b00 ,
    POLYSIZE, 0b10 ,
));
```
```c
(tmp & ~CRC_CR_REV_OUT_Msk & ~CRC_CR_REV_IN_Msk & ~CRC_CR_POLYSIZE_Msk);

(tmp | (((0b10) << CRC_CR_REV_OUT_Pos ) & CRC_CR_REV_OUT_Msk )
     | (((0b11) << CRC_CR_REV_IN_Pos  ) & CRC_CR_REV_IN_Msk  )
     | (((123 ) << CRC_CR_POLYSIZE_Pos) & CRC_CR_POLYSIZE_Msk)
);
```

By combining these two macros,
we can get our `CMSIS_SET` macro.

```c
#define CMSIS_SET(PERIPHERAL, REGISTER, ...)                                         \
      (PERIPHERAL->REGISTER =                                                        \
      (PERIPHERAL->REGISTER _MAP(_CLEAR_BITS, PERIPHERAL##_##REGISTER, __VA_ARGS__)) \
                            _MAP(_SET_BITS  , PERIPHERAL##_##REGISTER, __VA_ARGS__))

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
Best of all,
it is _**very convenient to use**_;
modifying more fields of the same register
is just a matter of additional rows
of field-value pairs.

However,
there are actually several issues
with `CMSIS_SET` as it stands right now,
but before we get to those issues,
let's look at the last C-preprocessor tool we need.





# The `##` operator and `CONCAT`.

The `##` operator welds two tokens into one token.

```c
#define MY_INT_TYPE(SIZE) int##SIZE##_t

MY_INT_TYPE(16)
MY_INT_TYPE(32)
MY_INT_TYPE(64)
```
```c
int16_t
int32_t
int64_t
```

For `MY_INT_TYPE`, there are three tokens:
`int`, `SIZE`, and `_t`.

For the macro call `MY_INT_TYPE(32)`,
this becomes `int`, `32`, and `_t`.

All joined together this becomes `int32_t`.

However,
the thing to note with the `##` operator
is that it performs _**concatenation before any macros are expanded**_.

```c
#define MY_INT_TYPE(SIZE) int##SIZE##_t
#define THIRTY_TWO        32

MY_INT_TYPE(32)
MY_INT_TYPE(THIRTY_TWO)
```
```c
int32_t
intTHIRTY_TWO_t
```

The reason why `MY_INT_TYPE(32)` worked is
because `SIZE` is not actually a macro,
but rather an argument to a macro,
so any instances of `SIZE` has already been replaced by `32` by then.

Likewise with `MY_INT_TYPE(THIRTY_TWO)`,
the `SIZE` argument was replaced with `THIRTY_TWO`,
but the concatenation was done next to make `intTHIRTY_TWO_t`
and not the expansion of `THIRTY_TWO` into `32`.

The way to fix this is to use _**indirection**_.

```c
#define CONCAT_(LEFT, RIGHT) LEFT##RIGHT
#define CONCAT(L, R)         CONCAT_(L, R)

#define MY_INT_TYPE(SIZE)    CONCAT(CONCAT(int, SIZE), _t)
#define THIRTY_TWO           32

MY_INT_TYPE(THIRTY_TWO)      // CONCAT(CONCAT(int, THIRTY_TWO), _t)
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





# Removing Peripheral Suffixes.

The issue with how `CMSIS_SET` is defined right now is that
the `PERIPHERAL##_##REGISTER##_Pos`/`_Msk` macros
are not always defined for a given `PERIPHERAL`.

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
are actually not defined in the CMSIS device header.

Instead,
it is macros like `SPI_CFG1_CRCEN_Msk` that are defined,
the difference being that there's no numeric suffix after `SPI`.

The rationale here makes sense;
all the SPI peripherals are more-or-less the same
when it comes to their registers,
so no need to bloat the CMSIS device header
with identical definitions.

But of course,
this is then a bit problematic for us.

A dumb solution here is to just manually define the missing macros.

```c
// ...

#define SPI3_CFG1_CRCEN_Msk   SPI_CFG1_CRCEN_Msk
#define SPI3_CFG1_CRCEN_Pos   SPI_CFG1_CRCEN_Pos
#define SPI3_CFG1_CRCSIZE_Msk SPI_CFG1_CRCSIZE_Msk
#define SPI3_CFG1_CRCSIZE_Pos SPI_CFG1_CRCSIZE_Pos
#define SPI3_CFG1_DSIZE_Msk   SPI_CFG1_DSIZE_Msk
#define SPI3_CFG1_DSIZE_Pos   SPI_CFG1_DSIZE_Pos
#define SPI3_CFG1_FTHLV_Msk   SPI_CFG1_FTHLV_Msk
#define SPI3_CFG1_FTHLV_Pos   SPI_CFG1_FTHLV_Msk

// ...
```

But this is tedious and error prone.

A better solution is to instead do this:

```c
#define SPI3_ SPI_
```

With a single macro,
we can map `SPI3_` into the suffix-less version that is `SPI_`;
this macro can be put into effect by using `CONCAT`.
[:link:](https://godbolt.org/z/TvzbKjn3a)

```c
#define CMSIS_SET(PERIPHERAL, REGISTER, ...)                                                 \
      (PERIPHERAL->REGISTER =                                                                \
      (PERIPHERAL->REGISTER _MAP(_CLEAR_BITS, CONCAT(PERIPHERAL##_, REGISTER), __VA_ARGS__)) \
                            _MAP(_SET_BITS  , CONCAT(PERIPHERAL##_, REGISTER), __VA_ARGS__))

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
then `CONCAT(PERIPHERAL##_, REGISTER)`
will be identical to `PERIPHERAL##_##REGISTER`.

This means that our earlier example with `CRC->CR` still works,
and extending the `CMSIS_SET` macro to work
with the other suffixed peripherals is just as easy as making another macro.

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

#define UART1 USART_
#define UART2 USART_
#define UART3 USART_
#define UART4 USART_
#define UART5 USART_

// ...
```

> [!NOTE]
> The CMSIS device header might use the `USART_` prefix instead of `UART_`,
> so this macro patch can be used for more than just "dropping the suffix".



# Patching Fields.

I often encounter discrepancies
between the CMSIS device header and the reference manual
when it comes to register names;
this is typically due to different naming conventions or just straight up typos.

For instance,
in STM32H533RET6's CMSIS device header,
the field `CKERPSEL` is a typo of `CKPERSEL`.
[:link:](https://github.com/STMicroelectronics/cmsis-device-h5/blob/5273b8f134ba65f5b8174c4141b711b5c0d295b2/Include/stm32h533xx.h#L14347C1-L14351C101)

```c
#define RCC_CCIPR5_CKERPSEL_Pos (30U)
#define RCC_CCIPR5_CKERPSEL_Msk (0x3UL << RCC_CCIPR5_CKERPSEL_Pos)     /*!< 0xC0000000 */
#define RCC_CCIPR5_CKERPSEL     RCC_CCIPR5_CKERPSEL_Msk
#define RCC_CCIPR5_CKERPSEL_0   (0x1UL << RCC_CCIPR5_CKERPSEL_Pos)     /*!< 0x40000000 */
#define RCC_CCIPR5_CKERPSEL_1   (0x2UL << RCC_CCIPR5_CKERPSEL_Pos)     /*!< 0x80000000 */
```

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/0cf87e1f-e5be-4537-8dad-432cfb37abc2" width="600px"></kbd></p>&nbsp;

Thus we end up having to use this misspelled macro unless we make a macro to fix it.

```c
#define RCC_CCIPR5_CKPERSEL_Pos RCC_CCIPR5_CKERPSEL_Pos
#define RCC_CCIPR5_CKPERSEL_Msk RCC_CCIPR5_CKERPSEL_Msk
```

While this isn't horrible,
we can actually use the same strategy of appending an underscore to `PERIPHERAL_REGISTER##_##FIELD`
and see if it expands to something else,
similiar to what we did with `PERIPHERAL`.

```
#define RCC_CCIPR5_CKPERSEL_ RCC_CCIPR5_CKERPSEL_
```

To use the macro patch,
we just need to update `_CLEAR_BITS` and `_SET_BITS`.
[:link:](https://godbolt.org/z/bdd4MYKef)

```c
#define _CLEAR_BITS(PERIPHERAL_REGISTER, FIELD, VALUE) \
    & ~CONCAT(PERIPHERAL_REGISTER##_##FIELD##_, Msk)

#define _SET_BITS(PERIPHERAL_REGISTER, FIELD, VALUE)              \
    | (((VALUE) << CONCAT(PERIPHERAL_REGISTER##_##FIELD##_, Pos)) \
                 & CONCAT(PERIPHERAL_REGISTER##_##FIELD##_, Msk))

CMSIS_SET(RCC, CCIPR5, CKPERSEL, 0b01); // Error! `RCC_CCIPR5_CKPERSEL_Pos` not defined!

#define RCC_CCIPR5_CKPERSEL_ RCC_CCIPR5_CKERPSEL_

CMSIS_SET(RCC, CCIPR5, CKPERSEL, 0b01); // Ok!
```

It's a small difference,
but nonetheless makes working with `CMSIS_SET` more adaptable.





# Patching Registers.

Sometimes the `REGISTER` in the `_Pos`/`_Msk` macros
do not match up with what can be found in the peripheral's struct definition.

For instance,
the CMSIS device header can define `DMA_SxPAR_PA`
which will imply a peripheral of `DMA`,
a register of `SxPAR`,
and a field of `PA`.
However,
the actual peripheral will be something like `DMA2_Stream3`
and the actual register is not `SxPAR` but rather `PAR`.

```c
/******************  Bit definition for DMA_SxPAR register  ********************/
#define DMA_SxPAR_PA_Pos         (0U)
#define DMA_SxPAR_PA_Msk         (0xFFFFFFFFUL << DMA_SxPAR_PA_Pos)            /*!< 0xFFFFFFFF */
#define DMA_SxPAR_PA             DMA_SxPAR_PA_Msk                              /*!< Peripheral Address */

// ...

/**
  * @brief DMA Controller
  */

typedef struct
{
  __IO uint32_t CR;     /*!< DMA stream x configuration register      */
  __IO uint32_t NDTR;   /*!< DMA stream x number of data register     */
  __IO uint32_t PAR;    /*!< DMA stream x peripheral address register */
  __IO uint32_t M0AR;   /*!< DMA stream x memory 0 address register   */
  __IO uint32_t M1AR;   /*!< DMA stream x memory 1 address register   */
  __IO uint32_t FCR;    /*!< DMA stream x FIFO control register       */
} DMA_Stream_TypeDef;

// ...

#define DMA2_Stream0 ((DMA_Stream_TypeDef *) DMA2_Stream0_BASE)
#define DMA2_Stream1 ((DMA_Stream_TypeDef *) DMA2_Stream1_BASE)
#define DMA2_Stream2 ((DMA_Stream_TypeDef *) DMA2_Stream2_BASE)
#define DMA2_Stream3 ((DMA_Stream_TypeDef *) DMA2_Stream3_BASE)
#define DMA2_Stream4 ((DMA_Stream_TypeDef *) DMA2_Stream4_BASE)
#define DMA2_Stream5 ((DMA_Stream_TypeDef *) DMA2_Stream5_BASE)
#define DMA2_Stream6 ((DMA_Stream_TypeDef *) DMA2_Stream6_BASE)
#define DMA2_Stream7 ((DMA_Stream_TypeDef *) DMA2_Stream7_BASE)

#define DMA1_Stream0 ((DMA_Stream_TypeDef *) DMA1_Stream0_BASE)
#define DMA1_Stream1 ((DMA_Stream_TypeDef *) DMA1_Stream1_BASE)
#define DMA1_Stream2 ((DMA_Stream_TypeDef *) DMA1_Stream2_BASE)
#define DMA1_Stream3 ((DMA_Stream_TypeDef *) DMA1_Stream3_BASE)
#define DMA1_Stream4 ((DMA_Stream_TypeDef *) DMA1_Stream4_BASE)
#define DMA1_Stream5 ((DMA_Stream_TypeDef *) DMA1_Stream5_BASE)
#define DMA1_Stream6 ((DMA_Stream_TypeDef *) DMA1_Stream6_BASE)
#define DMA1_Stream7 ((DMA_Stream_TypeDef *) DMA1_Stream7_BASE)
```

So the first thing we need to do is
make a mapping to go from `DMA{x}_Stream{y}` to just `DMA_`
in the exact same procedure we did to remove the suffix of peripheral names.

```c
#define DMA2_Stream0 DMA_
#define DMA2_Stream1 DMA_
#define DMA2_Stream2 DMA_
#define DMA2_Stream3 DMA_
#define DMA2_Stream4 DMA_
#define DMA2_Stream5 DMA_
#define DMA2_Stream6 DMA_
#define DMA2_Stream7 DMA_

#define DMA1_Stream0 DMA_
#define DMA1_Stream1 DMA_
#define DMA1_Stream2 DMA_
#define DMA1_Stream3 DMA_
#define DMA1_Stream4 DMA_
#define DMA1_Stream5 DMA_
#define DMA1_Stream6 DMA_
#define DMA1_Stream7 DMA_
```

So the above is actually nothing new.

What is new, however,
is how we account for the fact that we have `DMA_SxPAR_PA`
but `DMA_Stream_TypeDef` has the member `PAR` and not `SxPAR`.

Fortunately,
we can apply the same underscore trick again
but for `PERIPHERAL_REGISTER` this time.
[:link:](https://godbolt.org/z/11o5YenvY)

```c
#define _CLEAR_BITS(PERIPHERAL_REGISTER, FIELD, VALUE) \
    & ~CONCAT(CONCAT(PERIPHERAL_REGISTER##_, FIELD##_), Msk)

#define _SET_BITS(PERIPHERAL_REGISTER, FIELD, VALUE)                      \
    | (((VALUE) << CONCAT(CONCAT(PERIPHERAL_REGISTER##_, FIELD##_), Pos)) \
                 & CONCAT(CONCAT(PERIPHERAL_REGISTER##_, FIELD##_), Msk))

CMSIS_SET(DMA2_Stream3, SxPAR, CKPERSEL, 0b01); // Error! No member `SxPAR` in `DMA_Stream_TypeDef`!

#define DMA_PAR_ DMA_SxPAR_

CMSIS_SET(DMA2_Stream3, PAR, CKPERSEL, 0b01); // Ok!
```

It'd be better if we could map `SxPAR` to `PAR`
instead of the other way around
since `SxPAR` is what appears in the reference manual,
but I don't think there's a good solution to
somehow determining that the `SxPAR` token is being used as the member of `DMA_Stream_TypeDef`
and that it should be remapped to `PAR`.
Regardless,
I rarely encounter this issue,
so I think this is a fine solution.





# Explicit Writing Location.

With some clean ups,
we have reached this point in our macro set.

```c
#define CONCAT_(LEFT, RIGHT)                             LEFT##RIGHT
#define CONCAT(L, R)                                     CONCAT_(L, R)
#define _PARENTHESES                                     ()
#define _EXPAND_0(...)                                   _EXPAND_1(_EXPAND_1(_EXPAND_1(__VA_ARGS__)))
#define _EXPAND_1(...)                                   _EXPAND_2(_EXPAND_2(_EXPAND_2(__VA_ARGS__)))
#define _EXPAND_2(...)                                   __VA_ARGS__
#define _MAP_APPLY(FUNCTION, SHARED, FIRST, SECOND, ...) FUNCTION(SHARED, FIRST, SECOND) __VA_OPT__(_MAP_APPLY_INDIRECT _PARENTHESES (FUNCTION, SHARED, __VA_ARGS__))
#define _MAP_APPLY_INDIRECT()                            _MAP_APPLY
#define _MAP(FUNCTION, SHARED, ...)                      __VA_OPT__(_EXPAND_0(_MAP_APPLY(FUNCTION, SHARED, __VA_ARGS__)))

#define _GET_POS(PERIPHERAL_REGISTER, FIELD)             CONCAT(CONCAT(PERIPHERAL_REGISTER##_, FIELD##_), Pos)
#define _GET_MSK(PERIPHERAL_REGISTER, FIELD)             CONCAT(CONCAT(PERIPHERAL_REGISTER##_, FIELD##_), Msk)

#define _CLEAR_BITS(PERIPHERAL_REGISTER, FIELD, VALUE) \
    & ~_GET_MSK(PERIPHERAL_REGISTER, FIELD)

#define _SET_BITS(PERIPHERAL_REGISTER, FIELD, VALUE)     \
    | (((VALUE) << _GET_POS(PERIPHERAL_REGISTER, FIELD)) \
                 & _GET_MSK(PERIPHERAL_REGISTER, FIELD))

#define CMSIS_SET(PERIPHERAL, REGISTER, ...)                                                        \
    ((void) (PERIPHERAL->REGISTER =                                                                 \
            (PERIPHERAL->REGISTER _MAP(_CLEAR_BITS, CONCAT(PERIPHERAL##_, REGISTER), __VA_ARGS__))  \
                                  _MAP(_SET_BITS  , CONCAT(PERIPHERAL##_, REGISTER), __VA_ARGS__)))
```

We now have `CMSIS_SET`,
which hopefully I've shown to be very powerful in doing RMWs conveniently and bug-free.

Except there is one edge-case that we can't do a macro patch for,
and it's when a struct-member is an array,
like `AFR` in `GPIO_TypeDef`.

```c
/**
  * @brief General Purpose I/O
  */
typedef struct
{
  __IO uint32_t MODER;       /*!< GPIO port mode register,               Address offset: 0x00      */
  __IO uint32_t OTYPER;      /*!< GPIO port output type register,        Address offset: 0x04      */
  __IO uint32_t OSPEEDR;     /*!< GPIO port output speed register,       Address offset: 0x08      */
  __IO uint32_t PUPDR;       /*!< GPIO port pull-up/pull-down register,  Address offset: 0x0C      */
  __IO uint32_t IDR;         /*!< GPIO port input data register,         Address offset: 0x10      */
  __IO uint32_t ODR;         /*!< GPIO port output data register,        Address offset: 0x14      */
  __IO uint32_t BSRR;        /*!< GPIO port bit set/reset  register,     Address offset: 0x18      */
  __IO uint32_t LCKR;        /*!< GPIO port configuration lock register, Address offset: 0x1C      */
  __IO uint32_t AFR[2];      /*!< GPIO alternate function registers,     Address offset: 0x20-0x24 */
  __IO uint32_t BRR;         /*!< GPIO Bit Reset register,               Address offset: 0x28      */
  __IO uint32_t HSLVR;       /*!< GPIO high-speed low voltage register,  Address offset: 0x2C      */
  __IO uint32_t SECCFGR;     /*!< GPIO secure configuration register,    Address offset: 0x30      */
} GPIO_TypeDef;
```

The reason why it's an array is because there's a high and low part,
to which the reference manual calls it `AFRH` and `AFRL` respectively.

Now as to _**why make it an array at all**_ is beyond me;
the ST people were probably trying to be clever here,
but this array usage is quite inconsistent.
If they actually wanted to be smart,
they would've used a union.

The only way around this is to actually provide both the struct-member
and the `PERIPHERAL_REGISTER` explicitly,
so what we'll do is define `CMSIS_WRITE` that does this
and make `CMSIS_SET` use `CMSIS_WRITE` under the hood.
[:link:](https://godbolt.org/z/P8rK1eT5a)

```c
#define CMSIS_WRITE(PERIPHERAL_REGISTER, VARIABLE, ...)                       \
    ((void) ((VARIABLE) =                                                     \
            ((VARIABLE) _MAP(_CLEAR_BITS, PERIPHERAL_REGISTER, __VA_ARGS__))  \
                        _MAP(_SET_BITS  , PERIPHERAL_REGISTER, __VA_ARGS__)))

#define CMSIS_SET(PERIPHERAL, REGISTER, ...) \
    CMSIS_WRITE(CONCAT(PERIPHERAL##_, REGISTER), PERIPHERAL->REGISTER, __VA_ARGS__)

CMSIS_SET(
    GPIOD , AFRH, // Error! No member `AFRH` in `GPIO_TypeDef`!
    AFSEL8, 7   ,
    AFSEL9, 7   ,
);

CMSIS_WRITE(
    GPIO_AFRH, GPIOD->AFR[1], // Ok!
    AFSEL8   , 7            ,
    AFSEL9   , 7            ,
);
```

This opens us to the vulnerability of loading and storing to the wrong register
(although at least the source and destination will be the same).

```c
CMSIS_WRITE(
    GPIO_AFRH, CRC->CR, // Hmm...
    AFSEL8   , 7      ,
    AFSEL9   , 7      ,
);
```

But I've found `CMSIS_SET` to be so applicable that `CMSIS_WRITE` is rarely ever used in my codebase,
so this being a potential bug is still quite slim.

> [!NOTE]
> Perhaps `CMSIS_WRITE` could end up being easily confused with `CMSIS_SET`,
> but I remember the difference between the two well
> because I use the shorter, more terse `CMSIS_SET` quite often
> and the longer, more verbose `CMSIS_WRITE` very rarely.





# Reads.

To complement `CMSIS_WRITE` and `CMSIS_SET`,
we can also define `CMSIS_READ` and `CMSIS_GET` to just read a register
without doing any writes.

```c
#define CMSIS_READ(PERIPHERAL_REGISTER, VARIABLE, FIELD)         \
    ((u32) (((VARIABLE) & _GET_MSK(PERIPHERAL_REGISTER, FIELD))  \
                       >> _GET_POS(PERIPHERAL_REGISTER, FIELD)))

#define CMSIS_GET(PERIPHERAL, REGISTER, FIELD) \
    CMSIS_READ(CONCAT(PERIPHERAL##_, REGISTER), PERIPHERAL->REGISTER, FIELD)
```

How these macros work is nothing really new.
[:link:](https://godbolt.org/z/4oxGqMhd5)

```c
if (CMSIS_GET(USART3, ISR, RXNE))
{
    // ...
}

while (!CMSIS_READ(USART_ISR, USART1->ISR, TXE));
```
```c
if (((u32) (((USART3->ISR) & USART_ISR_RXNE_Msk) >> USART_ISR_RXNE_Pos)))
{
    // ...
}

while (!((u32) (((USART1->ISR) & USART_ISR_TXE_Msk) >> USART_ISR_TXE_Pos)));
```

I've also occasionally had the need to read from the same register multiple times for different fields,
but to ensure I only read the register once,
I'd store it in a temporary variable.
So for this scenario,
we can define `CMSIS_GET_FROM`
which is identical to `CMSIS_GET` but instead of reading from `PERIPHERAL->REGISTER`,
we allow for it to be from anything.

```c
#define CMSIS_GET_FROM(VARIABLE, PERIPHERAL, REGISTER, FIELD) \
    CMSIS_READ(CONCAT(PERIPHERAL##_, REGISTER), VARIABLE, FIELD)

u32 status_snapshot = SDMMC->STA;

if (CMSIS_GET_FROM(status_snapshot, SDMMC, STA, BUSYD0END))
{
    // ...
}
else if (CMSIS_GET_FROM(status_snapshot, SDMMC, STA, BUSYD0))
{
    // ...
}
else if (CMSIS_GET_FROM(status_snapshot, SDMMC, STA, DPSMACT))
{
    // ...
}
else
{
    // ...
}
```
```c
u32 status_snapshot = SDMMC->STA;

if (((u32) (((status_snapshot) & SDMMC_STA_BUSYD0END_Msk) >> SDMMC_STA_BUSYD0END_Pos)))
{
    // ...
}
else if (((u32) (((status_snapshot) & SDMMC_STA_BUSYD0_Msk) >> SDMMC_STA_BUSYD0_Pos)))
{
    // ...
}
else if (((u32) (((status_snapshot) & SDMMC_STA_DPSMACT_Msk) >> SDMMC_STA_DPSMACT_Pos)))
{
    // ...
}
else
{
    // ...
}
```




# Compiler Errors.

So hopefully I've convinced you on the power of `CMSIS_SET` and its related cousins,
so what's the catch?

Perhaps bad compiler error messages;
check out this output from `arm-none-eabi-gcc` when there's a typo of a register field name.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/d22be561-b23c-455c-a8df-5e2e339e35e4" width="600px"></kbd></p>&nbsp;

This is mostly coming from GCC trying to explain every single expansion step in `_MAP`,
but unfortunately it's more noise than signal.

The solution that I've come to accept is to use
the `-fcompare-debug-second` flag to make GCC stop emitting notes;
this makes only the actual error itself be shown.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/a16c487e-6b72-419f-a5f0-4b6fd2d3de74" width="600px"></kbd></p>&nbsp;

The `-fcompare-debug-second` removes every other instance of notes too,
so this means `#pragma message` will also be supressed.

A better solution would be GCC having an option to limit the amount of notes emitted,
but no such thing exists as of writing.

Furthermore, `-fcompare-debug-second` is only for GCC;
I have never used any other compiler,
so I wouldn't know the magic incantation needed to improve the error messages.





# That's All, Folks!

For convenience,
here is the final set of macros that we've built up to.

```c
#define _PARENTHESES                                 ()
#define _EXPAND_0(...)                               _EXPAND_1(_EXPAND_1(_EXPAND_1(__VA_ARGS__)))
#define _EXPAND_1(...)                               _EXPAND_2(_EXPAND_2(_EXPAND_2(__VA_ARGS__)))
#define _EXPAND_2(...)                               __VA_ARGS__
#define _MAP__(FUNCTION, SHARED, FIRST, SECOND, ...) FUNCTION(SHARED, FIRST, SECOND) __VA_OPT__(_MAP_ _PARENTHESES (FUNCTION, SHARED, __VA_ARGS__))
#define _MAP_()                                      _MAP__
#define _MAP(FUNCTION, PERIPHERAL_REGISTER, ...)     __VA_OPT__(_EXPAND_0(_MAP__(FUNCTION, PERIPHERAL_REGISTER, __VA_ARGS__)))

#define _GET_POS(PERIPHERAL_REGISTER, FIELD)         CONCAT(CONCAT(PERIPHERAL_REGISTER##_, FIELD##_), Pos)
#define _GET_MSK(PERIPHERAL_REGISTER, FIELD)         CONCAT(CONCAT(PERIPHERAL_REGISTER##_, FIELD##_), Msk)

#define _CLEAR_BITS(PERIPHERAL_REGISTER, FIELD, VALUE) \
    & ~_GET_MSK(PERIPHERAL_REGISTER, FIELD)

#define _SET_BITS(PERIPHERAL_REGISTER, FIELD, VALUE)     \
    | (((VALUE) << _GET_POS(PERIPHERAL_REGISTER, FIELD)) \
                 & _GET_MSK(PERIPHERAL_REGISTER, FIELD))

#define CMSIS_READ(PERIPHERAL_REGISTER, VARIABLE, FIELD)         \
    ((u32) (((VARIABLE) & _GET_MSK(PERIPHERAL_REGISTER, FIELD))  \
                       >> _GET_POS(PERIPHERAL_REGISTER, FIELD)))

#define CMSIS_WRITE(PERIPHERAL_REGISTER, VARIABLE, ...)                       \
    ((void) ((VARIABLE) =                                                     \
            ((VARIABLE) _MAP(_CLEAR_BITS, PERIPHERAL_REGISTER, __VA_ARGS__))  \
                        _MAP(_SET_BITS  , PERIPHERAL_REGISTER, __VA_ARGS__)))

#define CMSIS_SET(PERIPHERAL, REGISTER, ...)                  CMSIS_WRITE(CONCAT(PERIPHERAL##_, REGISTER), PERIPHERAL->REGISTER, __VA_ARGS__)
#define CMSIS_GET(PERIPHERAL, REGISTER, FIELD)                CMSIS_READ (CONCAT(PERIPHERAL##_, REGISTER), PERIPHERAL->REGISTER, FIELD      )
#define CMSIS_GET_FROM(VARIABLE, PERIPHERAL, REGISTER, FIELD) CMSIS_READ (CONCAT(PERIPHERAL##_, REGISTER), VARIABLE            , FIELD      )
```

Perhaps the STM32 community will take note and start using these.

But in any case,
I've found these macros to be indispensible for my bare-metal programming.
