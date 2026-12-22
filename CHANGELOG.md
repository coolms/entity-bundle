# Changelog

All notable changes to `coolms/entity-bundle` are recorded here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning is described in the [CoolMS contributing guide](https://github.com/coolms/.github/blob/develop/CONTRIBUTING.md)
-- read it before assuming what a major number means here.

!! Entries dated before 2026-09-01 were **reconstructed** from tags and commit
history when this file was created. Every entry after that is written in the
same commit as the change it describes.

## 2.0.0-alpha7 - 2026-12-22

### Changed

- API Platform 5.1 is accepted beside 4.2 and later. An application chooses with its own constraint; nothing in the
  bundle changes for one that stays on 4.

## 2.0.0-alpha6 - 2026-10-17

### Changed: every coolms requirement names the release this one is built against

coolms/core 2.0.0-alpha4, coolms/core-bundle 2.0.0-alpha7, coolms/entity
2.0.0-alpha5 and coolms/entity-application 2.0.0-alpha3, or later. At `^2.0`
the lowest versions still used their earlier namespaces, and coolms/entity
before 2.0.0-alpha5 has no read guard, so an older sibling installed beside
this release would leave classes undefined.

### Fixed: the bundle alone compiles, and every alias it declares resolves

Four aliases named classes nothing registered -- the alias registry, the field
descriptor, the entity alias resolver and the virtual-field registry -- and the
alias resolver's repository registry had no binding at all, so an application
that installs the bundle without its own scan of the entity packages failed to
compile as soon as anything asked for one of them. The extension now registers
each target beside its alias.

### Added: no runtime fields when no Field package is installed

coolms/entity declares two ports the Field family fills: the runtime field
schema and the field metadata. Without a Field package nothing bound them, and
the schema lookup and the schema provider could not be built. The bundle now
binds both to `CoolMS\Entity\Bundle\Field\NoRuntimeFields` -- no record-defined
fields, no metadata, no file overrides -- only for a port no other package has
bound, so an installed Field package always wins.

### Added: a default read guard that refuses every record

The bundle registers `CoolMS\Entity\Security\NoRecordIsReadable` and aliases
`RecordReadGuardInterface` to it. Every template read of a record asks that
guard -- the default entity resolver, and the alias resolver and widgets when
they are enabled -- so a host that declares nothing renders every record as
unavailable, never as fully readable. A host points the alias at its own guard
to say what a template may read.

The alias reaches only what the container builds. A resolver or widget a host
constructs by hand gets its own built-in default, `NoRecordIsReadable`, whatever
the alias names -- it fails closed -- so pass the guard to it yourself.

## 2.0.0-alpha5 - 2026-10-09

### Changed: the entity template widgets are off unless the application enables them

Whether a site offers `{widget:entity:find}` and `{widget:entity:findAll}` is now
decided in one place, this bundle's configuration:

```yaml
entity:
    template_widgets: true   # default false
```

With the switch on, the bundle registers both renderers itself. With it off, the
default, neither reaches dtmpl's widget registry, including when an application's
own service glob over `coolms/entity-application` registers them. That glob used
to be how they were enabled, and it no longer is. A template that calls either
widget with the switch off renders nothing in its place, as for any widget the
registry does not know.

An application that relies on the two widgets sets `template_widgets: true`.

### Fixed: a module's entity factories are served with autoconfiguration off

`EntityFactoryRegistrationTrait::registerEntityFactory()` registered the
module's factory locator autoconfigured and left its `container.service_locator`
tag to autoconfiguration, which adds it to every `ServiceLocator` in a
full-stack application. That tag is what turns the inline factory definitions
into the lazy factories a locator serves, so in an application with
autoconfiguration off the first `get()` failed. The locator now carries the tag
itself. An application that autoconfigures sees no change.

### Fixed: an application whose default entity manager is not named `central` compiles

`ExtrasFieldMappingDriver` and `TraitMappingDriver` decorated
`doctrine.orm.central_metadata_driver`, a name written into the bundle. An
application with any other default manager, such as the `default` that a stock
DoctrineBundle configuration gives, failed to compile, because decorating a
service that does not exist is an error. Both now decorate the metadata driver
of the application's default entity manager, read from
`doctrine.default_entity_manager`. With no metadata driver at all, the two are
removed rather than left to fail the build. An application whose default manager
is `central` sees no change.

## 2.0.0-alpha4 - 2026-10-07

### Removed

- The bundle no longer registers or wires
  `CoolMS\Entity\Doctrine\Cache\ExtrasSchemaCacheInvalidator`, which
  `coolms/entity-doctrine` removes in the same generation. None of its four
  operations had a reader: the Doctrine metadata key it deleted is not the key
  Doctrine writes, the `dynamic_schema_*` tags it invalidated are written by
  nothing, the API Platform key it deleted lives in a different pool under a
  different name, and the runtime metadata it reset is never built from field
  definitions. A caller that injected it by class name will no longer find the
  service; there is no replacement, because there was no effect to replace.

### Added

- Declares `support` -- `issues` and `source` -- so a page imported from this
  package, and the catalogue, know where a correction is filed. Packagist filled
  the gap from GitHub when the manifest was silent; the declared field is the
  one that holds on any registry.

**`Dtmpl\TemplateAliasResolver` answers the template engine's `@alias`
question from the entity alias registry.** `coolms/dtmpl` declares
`Validation\AliasResolverInterface` and its validator asks it which class an
`@alias` stands for; this bundle owns the aliases `ClassMeta` declares, so it
provides the answer: `resolve()` admits every registered alias, singular and
collection alike, and `knownAliases()` lists the singular ones an author is told
to choose from when a typo is refused. The extension registers the resolver and
aliases the port to it, beside the registry alias it reads from.

### Changed

**Requires `coolms/dtmpl` `^2.2` directly.** The engine was already installed
through `coolms/entity-application`; the resolver imports it, so the dependency
is named where it is used, at the floor that carries the port. Until 2.2.0 is
tagged, CI resolves the engine from its `develop` branch like the other
siblings.

## 2.0.0-alpha3 - 2026-09-09
### Changed

!! **The namespace nests under the domain root: `CoolMS\EntityBundle\` becomes
`CoolMS\Entity\Bundle\`.** The package name is unchanged. Every layer in a family
now carries a segment equal to its suffix, and the domain package keeps the root
prefix.

This release also follows the application tier's rename to
`coolms/entity-application`.

- The alias registry is described as the dictionary it is, rather than by the
  slice that added it.
- The entity-picker endpoint is documented.
- Comments, docblocks and changelogs are ascii.
- Development-only files are export-ignored.

## 2.0.0-alpha2 - 2026-09-03

### Fixed

**`VirtualFieldServicesPass` no longer force-loads every class in the
container.** It called `class_exists()` on the class of every definition, and
a container holds classes from every installed bundle -- not only this one.
Some of those extend an optional dependency the application never installed,
and loading one is a fatal at container-build time:

- `doctrine/doctrine-bundle` ships `Twig\DoctrineExtension`, which extends
  `Twig\Extension\AbstractExtension`, while declaring `twig/twig` nowhere --
  not in `require`, `require-dev` or `suggest`;
- `symfony/translation` ships `Extractor\Visitor\*`, which implement
  `PhpParser\NodeVisitor`, while `nikic/php-parser` is optional.

Either one stopped an application booting with
`Uncaught Error: Class "..." not found` in a tree that had never asked for
the library. **Installing the missing library is not the fix** -- adding
`twig/twig` to escape the first only produced the second. A class that will
not load is one this bundle does not own, so it is skipped rather than
treated as an error.

Invisible in the CoolMS application, which requires `symfony/twig-bundle`.
Found from a clean checkout of a minimal application that requires neither.

A regression test plants an autoloader that throws for one class name --
what PHP does when a parent class is missing -- and asserts the pass leaves
the definition alone. It errors against 2.0.0-alpha1.
## 2.0.0-alpha1 - 2026-09-01

**A pre-release. It carries no compatibility promise**, which is the honest
statement of where the platform is: the shape is still moving, and a stable tag
would be a promise that cannot be kept yet.

Composer will not install it under default stability. Set

```json
"minimum-stability": "alpha",
"prefer-stable": true
```

in your root `composer.json`, then:

```
composer require coolms/entity-bundle:^2.0 coolms/core-doctrine:^2.0 coolms/entity-doctrine:^2.0
```

`prefer-stable` keeps every other dependency of yours on its newest stable
release, so this loosening applies to what actually needs it and nothing else.

!! **The adapter is part of the command, not an extra.** `coolms/entity-
bundle` reaches BOTH `coolms/core-application` and `coolms/entity-application`, and each
requires its own persistence implementation -- virtual packages: nothing
provides it until you choose an implementation, and Composer reports the
virtual name, which reads like a broken package rather than a missing
argument.

!! **A per-package flag is not enough here.** `composer require
coolms/entity-bundle:^2.0@alpha` admits the alpha of the package it names and
**nothing behind it**, so the siblings this one pulls in still fail to resolve.
Composer reports it against the sibling, not against what you asked for.

A bare `composer require coolms/entity-bundle` does not install the wrong
thing quietly -- it refuses, naming `coolms/entity-persistence-
implementation`. That is a virtual package, so the message reads like a broken
dependency rather than a missing argument.

Releases are suspended while development is moving fast and there are no
external consumers of these packages. This tag establishes the baseline the
documentation describes; nothing follows it until somebody outside the project
installs one, at which point the release policy resumes.

### Fixed: the installation command in the readme names the adapter

`composer require coolms/entity-bundle` on its own cannot resolve. This package
requires a virtual persistence-implementation package, and only an adapter
provides one, so Composer reports that the virtual package "could not be found
in any version" -- which reads like a broken package rather than a missing
argument.

The readme now leads with the command that works:
`composer require coolms/entity-bundle coolms/entity-doctrine`.

### The v2 generation -- a version number, and nothing else

This release moves `coolms/entity-bundle` to `2.0.0` **without a single change to its
code**. Nothing was added, removed, renamed or fixed.

Every CoolMS platform package -- everything that requires `coolms/core` --
shares a major number, so that a set of packages carrying the same major is
known to work together. The whole set crosses to v2 at once, and this package
has nothing else in the crossing.

Before the shared major existed, `composer require coolms/entity-bundle`
resolved the entire set backwards onto its first generation -- including a
template engine from before output encoding existed -- and Composer reported
success. A shared major makes that resolution unreachable by accident.

**Upgrading: widen your constraint from `^1.0` to `^2.0`. There is nothing
else to do.** No class, signature, or behaviour changed. Breaks are announced as
deprecations in a minor and removed at a generation boundary; this boundary
removes none, because there were none to remove.

The standalone libraries published alongside the platform -- `coolms/rql`,
`coolms/rql-doctrine`, `coolms/dtmpl`, `coolms/dtmpl-bundle` -- do **not** take
this major. They have users who never touch CoolMS, and their numbers answer to
their own APIs.

### Changed: sibling constraints move to the v2 generation

- `coolms/core`: `^1.0` to `^2.0`
- `coolms/core-bundle`: `^1.0` to `^2.0`
- `coolms/entity`: `^1.0` to `^2.0`
- `coolms/entity-application`: `^1.0` to `^2.0`
- `coolms/entity-doctrine`: `^1.0` to `^2.0`


The constraints on `coolms/rql` and `coolms/rql-doctrine` are unchanged. Those
are standalone libraries and do not take the platform generation.

## 1.0.0 - 2026-08-18

First release. Symfony integration for `coolms/entity`: the bundle and its
extension, the extras infrastructure compiler passes, API Platform property
metadata factories for dynamic fields, and the entity search endpoint.
