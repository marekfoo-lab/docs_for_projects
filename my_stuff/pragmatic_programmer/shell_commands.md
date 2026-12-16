# Some usefull shell commands

## Processes
pgrep -af mojappka -> returns only PID witout messy info

ps -fp $(pgrep -d, mojappka)

btop, htop - shows grapihical resource usage

## Check if localization exists

ls /home/furmama/git/gitlab/judex-ri-backend/docs/project/materials/xhe 2>/dev/null || echo "DIR_NOT_FOUND"

## Compare content

diff <(ls /home/furmama/git/gitlab/judex-ri-backend/core/schema/src/main/resources/xsd/FCO/ecodex_06/codelist/standard/) <(ls /home/furmama/git/gitlab/judex-ri-backend/core/schema/src/main/resources/xsd/FCO/ecodex_11/codelist/standard/)

## Removing impl

find /home/furmama/git/my_projects/java_hexagonal_arch_demo -name "*.iml" -delete