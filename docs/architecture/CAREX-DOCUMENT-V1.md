# ART Dox · Předání dokumentu z CareX

Status `PROPOSED` · `carex.dox/1` · M00 FOUNDATION · 29. 12. 2026

**Need.** CareX potřebuje potvrdit převzetí konkrétní kopie a oddělit její čtení od správy historie rodiny.

**Reuse.** Vlastníkem původního záznamu je CareX. Dox potvrzuje přijatou kopii. Guard pro každou kontrolu přijímá jen čtyři hodnoty podle [schématu](carex-document-v1.schema.json) v části `$defs.guard`. Do Tax se nic nepředává.

**Complexity delta.** Jeden návrh schématu JSON Schema 2020-12 se dvěma dílčími definicemi. Stanovuje hranici pro lokální přijímač v testovacím režimu CareX. V Dox se nemění produktový kód, technologie, povolení vývoje ani stav M00.

**Coverage and UX.** Uživatel vybere jediný zápis a účel péče, potvrdí oprávnění a datum platnosti. Bez výslovného souhlasu se nic nepředává. Předává se text, zdroj, datum, případně opsaný kód a zmenšená šedotónová kopie. Snímek není originál. Rozměry určují počet bajtů dekódovaných z base64. SHA-256 snímku se počítá nad těmito bajty. Předání nepřenáší celý profil, seznam příjemců, oprávnění ani historii.

**Protected invariants.** Odesílatel a příjemce vážou kopii na rodinu, osobu a událost. Jedna aktivní kopie pro každou takovou trojici. Potvrzení obsahuje neprůhledné `ref` a SHA-256 skutečně uložených bajtů obálky UTF-8. Přijímač nezmění serializaci. Otisk sám o sobě neopravňuje ke čtení. Shoda po zpětném načtení je podmínkou potvrzení transakce. Při chybě se zápis vrátí zpět. Poškození po převzetí pozastaví čtení a vyvolá kontrolu. Nové sdílení vyžaduje zároveň platnou delegaci profilu a výslovné pověření ke kopii. Odejmutí profilu ruší i delegaci kopie. Datum platí včetně posledního dne v Praze. Od sedmi dnů před koncem Guard hlásí blížící se termín, poté čtení blokuje. Odvolání souhlasu odstraní aktivní kopii. Původní zápis se spravuje samostatně. Po odvolání se stará verze požadavku nesmí uplatnit. Audit v CareX eviduje činnost, čas, aktéra a identifikátor.

**Evidence.** Ověřit obálku, potvrzení a vstup Guard proti schématu, odmítnutí dalších polí, verze a chybějících pixelů. Regrese CareX ověřují izolaci rodin a oprávnění, neplatný otisk, opakování, přístup po odvolání a zánik kopie. Před skutečným provozem vyžaduje rozhodnutí o M00, zabezpečení transportu, identitách, oprávněních, uchování a výmazu včetně záloh a o kompatibilitě případné nové verze samostatné schválení.
