Welcome to the StudentAgentModel wiki!

Follow this to get coverall running
https://www.wlangiewicz.com/2014/10/06/add-code-coverage-metrics-to-your-maven-project/

Your travis.yml should look like

    language: java
    jdk: oraclejdk8
    after_success:
      - mvn clean test jacoco:report coveralls:report