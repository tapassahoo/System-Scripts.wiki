Welcome to the system-scripts wiki!
#*/30 * * * *  /usr/local/bin/pull_data_from_plot.sh >> /Users/tsahoo/Library/Logs/pull_data_from_graham.log 2>&1
*/30 * * * *  /usr/local/bin/pull_data_from_graham.sh >> /Users/tsahoo/Library/Logs/pull_data_from_graham.log 2>&1
*/30 * * * *  /usr/local/bin/pull_data_from_cedar.sh >> /Users/tsahoo/Library/Logs/pull_data_from_cedar.log 2>&1
*/30 * * * *  /usr/local/bin/pull_data_from_feynman.sh >> /Users/tsahoo/Library/Logs/pull_data_from_feynman.log 2>&1
*/30 * * * *  /usr/local/bin/push_article_uw.sh >> /Users/tsahoo/Library/Logs/push_article_uw.log 2>&1
@reboot /usr/local/bin/remove_logs.sh > /dev/null 2>&1

#!/bin/bash
#rsync -avzhe ssh /Users/tsahoo/Documents/MyArticles/dipole_pimc/* feynman:/home/tapas/manuscript/dipole_pimc/