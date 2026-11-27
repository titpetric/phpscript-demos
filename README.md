# phpscript demos

The repository contains demo applications for:

- [titpetric/phpscript](https://github.com/titpetric/phpscript)
- [titpetric/phpx](https://github.com/titpetric/phpx)


Each application added should contain:

- a configured `phpscript.yml`
- a database migrations source in `schema/*.up.sql`
- a `code/DAO/<Area>.php` to implement SQL storage APIs
- a consistent design system: [page, layout, component]


Some applications get updates before others, so the tendency is to maintain the applications as their own areas and have them runnable with `phpscript server` or `phpx server` respectively.

| Folder  | Description                                                                                                                                                                                                                                                                                                                                                 | Runtime                                                                                                                                                                                                                                                                     | State                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| dbadmin | A database management tool similar to phpMyAdmin, able to edit schema and records over multiple databases. It should allow to connect to and manage / interface SQLite databases, and MySQL or Postgres as well. Additional drivers are added by extending phpscript, and in such a case the application could run unmodified under the customized runtime. | Uses phpscript specific APIs, no PHP compatibility, uses PS namespace, uses [titpetric/minitpl](https://github.com/titpetric/minitpl). Demonstrated limited capability of reusing existing PHP ecosystem, namely `composer` and an existing PHP project, a template engine. | Unused. In practice I've modelled ERD-like workflows to design, redesign and refactor database schema. This puts a coding agent in the loop and allows for testing and linting the migrations, and I rarely need a management interface. The little management that I need can be acomplished with APIs or some kind of state management for users and policies of a database. While I could use dbadmin for that, I'm more likely to lean into the richer workflow. |
