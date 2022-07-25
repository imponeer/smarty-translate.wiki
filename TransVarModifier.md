##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!# Imponeer\Smarty\Extensions\Translate\TransVarModifier

Trans var modifier (aka filter) similar as twig trans function

## Implements:
Imponeer\Contracts\Smarty\Extension\SmartyModifierInterface, Imponeer\Contracts\Smarty\Extension\SmartyExtensionInterface



## Methods

| Name | Description |
|------|-------------|
|[__construct](#transvarmodifier__construct)|TransVarModifier constructor.|
|[execute](#transvarmodifierexecute)|Executes modifier|
|[getName](#transvarmodifiergetname)||




### TransVarModifier::__construct

**Description**

```php
public __construct (\TranslatorInterface $translator)
```

TransVarModifier constructor.



**Parameters**

* `(\TranslatorInterface) $translator`

**Return Values**

`void`


<hr />


### TransVarModifier::execute

**Description**

```php
public execute (string $message, array $parameters, string|null $domain, string|null $locale)
```

Executes modifier



**Parameters**

* `(string) $message`
: Message or id string to translate
* `(array) $parameters`
: Translation parameters
* `(string|null) $domain`
: Translation domain
* `(string|null) $locale`
: Locale

**Return Values**

`string`




<hr />


### TransVarModifier::getName

**Description**

```php
 getName (void)
```





**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

