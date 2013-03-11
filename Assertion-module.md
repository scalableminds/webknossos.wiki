Folgende Assert-Funktionen sind derzeit implementiert und können ohne Einbinden eines zusätzlichen Module (jQuery vorausgesetzt) verwendet werden:

    $.fn.assert(message, sizeOrCallback): Chained selector assertions.
    $.assert(value, message): Boolean assertion.
    $.assertDeepEquals(value, expected, message): Recursive equality assertion.
    $.assertEmpty(value, message): Empty assertion.
    $.assertEquals(value, expected, message): Equality assertion, no recursion.
    $.assertIs(value, type, message): Type assertion.
    $.assertNot(value, message): Boolean assertion for false.
    $.assertNotDeepEquals(value, expected, message): Recursive unequality assertion.
    $.assertNotEmpty(value, message): Non-empty assertion.
    $.assertNotEquals(value, expected, message): Unequality assertion, no recursion.
    $.assertNotIs(value, type, message): Type assertion inverted.
    $.assertNotSame(value, expected, message): Strict unequality assertion.
    $.assertSame(value, expected, message): Strict equality assertion.

Abweichend zu obiger API besitzt jede Funktion einen weiteren Parameter. Das hier übergebene Objekt wird mit der Assertion gelogged um beispielsweise die Werte wichtiger Variablem im Kontext der Assertion zu sichern.

Außerdem können Variablen zum globalen Kontext jeder Assertion hinzugefügt werden mittels:

$.assertExtendContext( { key: value, key2: value2 } )

Dieser globale Kontext wird mit jeder Assertion erfasst und sollte daher nur wichtige, allgemeine Informationen enthalten ("Tracing-ID, Dataset-ID …")

Die auf dem Server geloggten Assertions können dann mittels branch.oxalis.at/assert angesehen werden.