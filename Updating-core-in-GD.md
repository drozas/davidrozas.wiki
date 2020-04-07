* Create backup via GD
* Put PHP into version 7.3 bc of the current version of the core
* Update permissions in update.php - see https://github.com/drozas/davidrozas/issues/46#issuecomment-610497489
* Create manual backup in GD
* Go to status and update all contrib : https://davidrozas.cc/admin/reports/updates/update
* For each, run update.php
* Do another backup via GD
* Enable log errors at https://davidrozas.cc/admin/config/development/logging (all messages)
* Update core via GD
** Getting Actualizando: Error: 2020-04-07 09:43:19.98827800 FAILURE [3; /opt/curlssl/bin/curl] https://davidrozas.cc/update.php/selection [http code=500] 
* Checking status is new core.
* Running update manually returns: Drupal\Core\Extension\Exception\UnknownExtensionException: The module piwik does not exist. in Drupal\Core\Extension\ExtensionList->get() (line 265 of core/lib/Drupal/Core/Extension/ExtensionList.php).
* Installing piwik temporarily and running update.php manually worked
* Change back error status at https://davidrozas.cc/admin/config/development/logging
* Update permissions in update.php - see https://github.com/drozas/davidrozas/issues/46#issuecomment-610497489