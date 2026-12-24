======================================
vbotka.freebsd_nginx 1.0 Release Notes
======================================

.. contents:: Topics


1.1.1
=====

Release Summary
---------------
Maintenace update.

Major Changes
-------------

Minor Changes
-------------


1.1.0
=====

Release Summary
---------------
Ansible 2.22 upgrade.
Supported versions 14.5, 15.1, and 15.2

Major Changes
-------------
* Update conf.yml. Write the configuration and then validate it. Restore from
  backup when validation fails. See the in-line comments.
* Update handlers. Restart or reload Nginx only if not already started.

Minor Changes
-------------
* Update README.md

Breaking Changes / Porting Guide
--------------------------------


1.0.2
=====

Release Summary
---------------
Update template default.j2

Major Changes
-------------

Minor Changes
-------------
* Update template default.j2; Filter dict_to_ast moved to to_ast.

1.0.1
=====

Release Summary
---------------
Update Ansible Galaxy meta data.

Major Changes
-------------

Minor Changes
-------------


1.0.0
=====

Release Summary
---------------
Initial commit.
