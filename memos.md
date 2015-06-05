# Maven build script for multiple projects

```bash
ARTIFACT_ID_PREFIX="xxxx-"
DEFAULT_GOALS="install"
TARGETS="parent common jodatime jpa mybatis2 mybatis3 recommended-dependencies recommended-web-dependencies security-core security-web web"
 
goals=$@
if test $# -eq 0 ; then
    goals=${DEFAULT_GOALS}
fi
 
echo "[INFO] Start a build."
 
for target in ${TARGETS}; do
    artifact=${ARTIFACT_ID_PREFIX}${target}
    if test -d ${artifact} ; then
        mvn clean ${goals} -f ${artifact}/pom.xml
        buildResult=$?
        if test ${buildResult} -ne 0 ; then
            echo "[ERROR] Failed a build."
            exit ${buildResult}
        fi
    fi
done
 
echo "[INFO] Finish a build."
```