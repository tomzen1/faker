# Random data generator for PHP

[![Latest Stable Version](https://poser.pugx.org/schalkt/faker/v)](//packagist.org/packages/schalkt/faker)
[![Total Downloads](https://poser.pugx.org/schalkt/faker/downloads)](//packagist.org/packages/schalkt/faker)
[![PHP Version](https://img.shields.io/packagist/php-v/schalkt/log.svg)](https://packagist.org/packages/schalkt/log)
[![License](https://poser.pugx.org/schalkt/faker/license)](//packagist.org/packages/schalkt/faker)
[![GitHub issues](https://img.shields.io/github/issues/schalkt/faker.svg?style=flat-square)](https://github.com/schalkt/faker/issues)
[![Build](https://github.com/schalkt/faker/actions/workflows/ci.yml/badge.svg)](https://github.com/schalkt/faker/actions/workflows/ci.yml)
[![GitHub stars](https://img.shields.io/github/stars/schalkt/log.svg)](https://github.com/schalkt/log/stargazers)


- randomly generated characters, words, sentences
- customizeble vowels and consonants
  - fake Esperanto (Evevete etet sek edeleme)
  - pattern look (DIBI.BOB.BO.DID.IBI.IBID.BID)
- word suffix for funny names (mikozy nadusy hetezy jukesy)

## Install

- `composer require schalkt/faker`

## Examples

```php

    require_once '/vendor/autoload.php';

    use Schalkt\Faker\Faker;

    $faker = Faker::init();

    $faker->fullname(5, 10); // Sutida Ohisovis
    $faker->firstname(7, 7, Faker::FIRST_VOWEL); // Emubefy
    $faker->lastname(5, 7); // Zusey
    $faker->email(); // punuw.honiw@ajesug.gax
    $faker->password(4, 4, 3, '.'); // W2gg.lsgq.FET0
    $faker->word(5); // focix
    $faker->words(5, ', '); // rabija, yigav, bacera, cunay, okzupu
    $faker->words(2, ' | ', 4, 4, Faker::FIRST_CONSONANT, ['zy', 'sy']); // dodosy | rivozy
    $faker->sentence(5); // Uxibawoz witowarehep effemerogola buinaxepugo nuxehow.
    $faker->text(3, 3, 3); // Icolivotuse rebotuk sulageye. Xaco najud quq.
    $faker->int(1, 1000); // 238
    $faker->float(100, 200, 4); // 175.3874
    $faker->boolean(); // true or false    
    $faker->repeat('.', 4, 4, 3, 'oOo'); // ....oOo....oOo....    
    $faker->repeat('#', 3, 3, 4, '-'); // ###-###-###-###
    $faker->repeat('124', 1, 5, 4, ' + '); // 2144 + 24444 + 444 + 22141
    $faker->mask('###-###-###-###', 'ABCDEFG'); // AAE-BAF-DDB-AAF
    $faker->mask('##-##-##-##', '01'); // 11-10-01-10
    $faker->pick(['CEO', 'CTO', 'Founder', 'Director'], 3, ', '); // Director, CEO, CTO
    $faker->date(); // 2001-07-21
    $faker->date('2024-01-01', '2024-12-31', 'Y.m.'); // 2024.02.
    $faker->hash('sha256'); // random hash
    $faker->token(32); // api token
    $faker->url(); // https://example.com/random
    $faker->domain(); // example.com
    $faker->city(); // Random City
    $faker->zipcode(4); // 1234
    $faker->country(); // Random Country
    $faker->streetName(); // Random Street Name
    $faker->street(); // Random Street Name 123
    $faker->address(); // Random Street Name 123, 1234 Random City, Random Country

```

### Fake esperente

```php

    require_once '/vendor/autoload.php';

    use Schalkt\Faker\Faker;

    $faker = Faker::init([
      'vowels' => 'e',
      'consonants' => 'bhdlmnkpstvz',
      'nextChar' => [
        'sameChar' => 0, // percent between 0-100
        'sameType' => 0, // percent between 0-100
        'double' => 0 // percent between 0-100
      ],
    ]);

    $faker->text(20, 3, 10); // Sedev emeze evekem ez denebebekepep...

```

## Suggested next development

A high-impact next step would be introducing a provider-based architecture with locale dictionaries.

Why this is useful:
- easier to extend (e.g. company names, product names, job titles, UUIDs, IBAN, VAT IDs)
- locale support becomes clean and explicit (`en`, `hu`, `de`, etc.)
- avoids bloating the core `Faker` class with many domain-specific methods

Proposed API direction:

```php
$faker = Faker::init(['locale' => 'hu']);

$faker->person()->fullName();
$faker->company()->name();
$faker->internet()->email();
$faker->finance()->iban('HU');
```

Implementation notes:
- keep current methods for backward compatibility
- add providers incrementally (`PersonProvider`, `CompanyProvider`, `InternetProvider`, `FinanceProvider`)
- add deterministic generation via optional seed support for repeatable tests
