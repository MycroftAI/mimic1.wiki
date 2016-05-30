# **Work In Progress: This page is not finished. This is not ready.**

Creating a new voice for mimic is not an easy task. As more voices are created,
more easy it will be to have new and better voices.


## Introduction

The text to speech conversion starts at `src/synth/cst_synth.c`. Here we can see
that the text to speech conversion can be divided in the following modules:

  1. Tokenizer
  2. Break function
  3. Text Analysis (token to words)
  4. Part of Speech tagger
  5. Phrasing
  6. Lexical insertion
  7. Pause insertion
  8. Intonation
  9. Post lexical function
  10. Duration
  11. F0 model
  12. Wave synth
  13. Post synth hook

If there is a mimic voice in your language, most of these modules will already
be written, otherwise you will need to adapt or write them for your language.

In this page we will consider the worst case (no other voice in your language). Even if
you are fortunate to have a voice in your language already, please try to
understand how the system works anyway, as you will need some understanding of
it to make your new voice work.

Steps 1-9 belong to language processing. Steps 10 (Duration) and 11 (F0 model)
depend on the method used in 12 (Wave synth), we may not require them. Step 13
is simply a hook, don't worry about it.

## Step 0. Creating a directory for your language code

First start by creating a directory in `lang/**/`, where `**` is the
[ISO 639-1](https://en.wikipedia.org/wiki/ISO_639-1) code for your language.
In case your language is not on the ISO 639-1, use the ISO 639-2 or the full
language name.

Examples:

 - Spanish: `lang/es/`
 - Asturian: `lang/ast/`

As you write the language modules, feel free to create files for them to write
your code. For instance:

 - Spanish tokenizer: `lang/es/es_tokenizer.c`

You will also need the language initializaton function. This function will be
used to assign the language parameters to our voices. These language parameters
are supposed to be common to all the voices in our language.

Let's start by write our initialization function `lang/es/es_init.c`. For now
it will be almost empty:

```c
void es_init(cst_voice *v)
{
    /* Basic generic functions that need to be registered always */
    basic_ff_register(v->ffunctions);

    /* 1. Tokenizer */
    /* TO DO */

    /* 2. Utterance break function */
    /* TO DO */

    /* 3. Text analyser */
    /* TO DO */

    /* 4. very simple POS tagger */
    /* TO DO */

    /* 5. Phrasing */
    /* TO DO */

    /* 6a. Phoneset */
    /* TO DO */


    /* 8. Intonation */
    /* TO DO */

    /* 10. Duration */
    /* TO DO? */

    /* 11. f0 model */
    /* TO DO? */

}
```



## Step 1. Tokenizer

The tokenizer splits the raw text into *tokens*. Raw text is expected in a specific encoding
for your language *(ideally we would support UTF-8, but for now we don't, see pull request #43)*.

A *token* is conceptually close to a *word*. For instance, for the English tokenizer, the sentence
`"Section I. Richard III was born in 1483"` would become the list of tokens
`["Section", "I", "Richard", "III", "was", "born", "in", "1483"]`. Each of those
tokens should have attached additional information:

 - prepunctuation
 - postpunctuation
 - whitespace information
 - single character symbols

### Mimic tokenizer

The tokenizer in mimic is implemented in `src/utils/cst_tokenstream.c`. Its main limitation
right now is that it assumes that `1 character==1 byte`, so no UTF-8 support or Unicode support is possible).

It allows to define these four strings (with default values):

  * whitespace information: `" \t\n\r"`
  * single character symbols: `""`
  * prepunctuation: `"\"'``({["`
  * postpunctuation: `"\"'``.,:;!?(){}[]"`

### Language customization

Choose a suitable text encoding (that assumes `1 character == 1 byte`).
Then customize the four strings to fit your language:

For instance for Catalan or Spanish:

 - Chosen encoding: `ISO-8859-15`
 - Parameters:

  * whitespace information: `" \t\n\r"`
  * single character symbols: `""`
  * prepunctuation: `"\xBF\xA1\"'``({[" /* '\xBF' == '¿', '\xA1' == '¡' */`
  * postpunctuation: `"\"'``.,:;!?(){}[]"`

Note that we have used in the prepunctuation two characters "¿" and "¡".
These characters represent in Spanish the beginning of a question and the beginning
of an exclamation sentence respectively and they do not belong to the ASCII subset.

As we want the source code to be as portable as possible, non ASCII characters in
code strings should be represented with `\x`-escaped codes. For instance, the
character "¿" in the ISO-8859-15 charset is represented with the byte `0xBF`, 
so we use `\xBF` in the code.

### Implementation

In `lang/es/es_tokenizer.c`:

```c
static const cst_string es_whitespace = " \t\n\r";
static const cst_string es_singlecharsymbols = "";
static const cst_string es_prepunctuation = "\xBF\xA1\"'`({["; /* '\xBF' == '¿', '\xA1' == '¡' */
static const cst_string es_punctuation = "\"'`.,:;!?(){}[]";

void es_init_tokenizer(cst_voice *v)
{
    feat_set_string(v->features, "text_encoding", "ISO-8859-15");
    feat_set_string(v->features, "text_whitespace", es_whitespace);
    feat_set_string(v->features, "text_postpunctuation", es_punctuation);
    feat_set_string(v->features, "text_prepunctuation", es_prepunctuation);
    feat_set_string(v->features, "text_singlecharsymbols", es_singlecharsymbols);
}
```

In `lang/es/es_init.c`:

```c
void es_init(cst_voice *v)
{
    /* Basic functions */
    basic_ff_register(v->ffunctions);

    /* 1. Tokenizer */
    es_init_tokenizer(v);
}
```

## Step 2. Break function

The utterance break function is used by `src/synth/mimic.c` to split the list
of tokens into utterances, to synthesize each utterance individually. Most latin
based languages can use the `default_utt_break` function defined in
`src/synth/cst_synth.c`. This function looks for paragraphs (two consecutive
new lines), questions, exclamation marks and stops to determine whether or not
the list of tokens should be split.


### Implementation

In `lang/es/es_init.c`:

```c
void es_init(cst_voice *v)
{
    /* Basic functions */
    basic_ff_register(v->ffunctions);

    /* 1. Tokenizer */
    es_init_tokenizer(v);

    /* 2. Utterance break function */
    feat_set(v->features,"utt_break",breakfunc_val(&default_utt_break));
}
```
 

## Step 3. Text analysis (token to words)

# **Work In progress**

In order to convert text to speech we need:

- *Text normalization*: Deal with numbers, dates, acronyms, abbreviations...
  Implementations: `lang/usenglish/us_text.c`
  "Section I. Richard III was born in 1483"
  "Section one. Richard the third was born in fourteen eighty-three".


```c
void es_init(cst_voice *v)
{
    /* Basic functions */
    basic_ff_register(v->ffunctions);

    /* 1. Tokenizer */
    es_init_tokenizer(v);

    /* 2. Utterance break function */
    feat_set(v->features,"utt_break",breakfunc_val(&default_utt_break));

    /* 3. Text analyser */
    feat_set(v->features,"tokentowords_func",itemfunc_val(&us_tokentowords));

    /* 4. very simple POS tagger */
    feat_set(v->features,"pos_tagger_cart",cart_val(&us_pos_cart));

    /* 5. Phrasing */
    feat_set(v->features,"phrasing_cart",cart_val(&us_phrasing_cart));

    /* 6a. Phoneset */
    feat_set(v->features,"phoneset",phoneset_val(&us_phoneset));
    feat_set_string(v->features,"silence",us_phoneset.silence);


    /* 8. Intonation */
    feat_set(v->features,"int_cart_accents",cart_val(&us_int_accent_cart));
    feat_set(v->features,"int_cart_tones",cart_val(&us_int_tone_cart));

    /* 10. Duration */
    feat_set(v->features,"dur_cart",cart_val(&us_durz_cart));
    feat_set(v->features,"dur_stats",dur_stats_val((dur_stats *)us_dur_stats));

    /* 11. f0 model */
    feat_set(v->features,"f0_model_func",uttfunc_val(&us_f0_model));
}
```