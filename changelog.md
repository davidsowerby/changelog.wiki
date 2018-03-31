
# Change Log for changelog


# [current build](https://github.com/davidsowerby/changelog/tree/) (2018-03-31)

## Summary

- Corrected version number
- Updated gitplus


## Issues closed
   None

## Detail

Corrected version number


---

Updated gitplus


---
---

# [0.7.1.0](https://github.com/davidsowerby/changelog/tree/0.7.1.0) (2018-03-30)

## Summary

- Updated kaytee plugin, this time to remove issue with integration tests
- Updated kaytee plugin
- Updated GitPlus and Kotlin


## Issues closed
   None

## Detail

Updated kaytee plugin, this time to remove issue with integration tests


---

Updated kaytee plugin


---

Updated GitPlus and Kotlin


---
---

# [0.7.0.0](https://github.com/davidsowerby/changelog/tree/0.7.0.0) (2017-09-26)

## Summary

- Fix [28](https://github.com/davidsowerby/changelog/issues/28) Loading from Jackson was incorrectly configured
- Fix [26](https://github.com/davidsowerby/changelog/issues/26) and Fix [24](https://github.com/davidsowerby/changelog/issues/24) Renamed configuration.outputFileSpec to outputDirectorySpec, config.branch is now a String, correct branch used for reading commits
- Fix [1](https://github.com/davidsowerby/changelog/issues/1) API calls reduced by storing issue data with the generated changelog.  Trial reduce generation from 86s to 12s


## Issues closed

### Fixes
- [24](https://github.com/davidsowerby/changelog/issues/24) Extract commits always uses 'develop' branch
- [28](https://github.com/davidsowerby/changelog/issues/28) cast error loading issue records
 

### Quality
- [26](https://github.com/davidsowerby/changelog/issues/26) config.outputFileSpec should be outputFileDir
 

### Enhancements
- [1](https://github.com/davidsowerby/changelog/issues/1) reduce API calls
 


## Detail

Fix [28](https://github.com/davidsowerby/changelog/issues/28) Loading from Jackson was incorrectly configured


---

Fix [26](https://github.com/davidsowerby/changelog/issues/26) and Fix [24](https://github.com/davidsowerby/changelog/issues/24) Renamed configuration.outputFileSpec to outputDirectorySpec, config.branch is now a String, correct branch used for reading commits

A remote branch is checked out if needed for commits, and not already present locally
Build quality gate enabled with thresholds deliberately set to fail


---

Fix [1](https://github.com/davidsowerby/changelog/issues/1) API calls reduced by storing issue data with the generated changelog.  Trial reduce generation from 86s to 12s

IssueRecords added.  Calls remote API only when issue not recorded locally.  Loads and saves issue data from/to file alongside the changelog. Configuration amended to allow disabling of this feature
FileLocator added. Separation of concerns


---
---

# [0.6.0.0](https://github.com/davidsowerby/changelog/tree/0.6.0.0) (2017-09-11)

## Summary

- See [21](https://github.com/davidsowerby/changelog/issues/21) All File type fields marked as @Transient and @JsonIgnore - these are context sensitive. GitPlus to 0.31.0.0 as it does the same


## Issues closed
   None

## Detail

See [21](https://github.com/davidsowerby/changelog/issues/21) All File type fields marked as @Transient and @JsonIgnore - these are context sensitive. GitPlus to 0.31.0.0 as it does the same


---
---

# [0.5.3.0](https://github.com/davidsowerby/changelog/tree/0.5.3.0) (2017-09-08)

## Summary

- Fix [22](https://github.com/davidsowerby/changelog/issues/22) Removed unnecessary Jackson dependencies,  updated GitPlus & some other dependencies


## Issues closed

### Quality
- [22](https://github.com/davidsowerby/changelog/issues/22) Jackson annotations unnecessary in build.gradle
 


## Detail

Fix [22](https://github.com/davidsowerby/changelog/issues/22) Removed unnecessary Jackson dependencies,  updated GitPlus & some other dependencies

GitPlus directed to use gradle.properties for API tokens etc
Gradle wrapper updated


---
---

# [0.5.2.0.1ec1c87](https://github.com/davidsowerby/changelog/tree/0.5.2.0.1ec1c87) (2017-07-24)

## Summary

- Fix [20](https://github.com/davidsowerby/changelog/issues/20) Updated GitPlus to 0.29.3.0.222ca19, which caused issue by throwing AssertionError not an exception
- update kaytee plugin to 0.15.2.0.  Removed redundant plugins (already provided by kaytee-plugin)
- Enable release (KayTee config)
- Fix [19](https://github.com/davidsowerby/changelog/issues/19) KayTee plugin applied
- Fix [18](https://github.com/davidsowerby/changelog/issues/18) Updated GitPlus
- Kotlin to 1.1.3-2


## Issues closed

### Fixes
- [20](https://github.com/davidsowerby/changelog/issues/20) Handle invalid issue references
 

### Tasks
- [18](https://github.com/davidsowerby/changelog/issues/18) Update gitplus uk.q3c.build:gitplus:0.29.2.0.d9c80c8
- [19](https://github.com/davidsowerby/changelog/issues/19) Apply KayTee plugin
 


## Detail

Fix [20](https://github.com/davidsowerby/changelog/issues/20) Updated GitPlus to 0.29.3.0.222ca19, which caused issue by throwing AssertionError not an exception


---

update kaytee plugin to 0.15.2.0.  Removed redundant plugins (already provided by kaytee-plugin)


---

Enable release (KayTee config)


---

Fix [19](https://github.com/davidsowerby/changelog/issues/19) KayTee plugin applied


---

Fix [18](https://github.com/davidsowerby/changelog/issues/18) Updated GitPlus


---

Kotlin to 1.1.3-2


---
---

# [0.4.20.0](https://github.com/davidsowerby/changelog/tree/0.4.20.0) (2017-06-26)

## Summary

- Updated gitPlus to 0.29.0.0.c862b83
- Updated gitPlus to 0.28.0.0.437a76d
- Updated gitPlus to 0.27.5.0.b9f4a9a
- Updated gitPlus to 0.27.5.0.b9f4a9a
- Updated gitPlus to 0.27.3.0.618ec20
- Updated gitPlus to 0.27.0.89


## Issues closed
   None

## Detail

Updated gitPlus to 0.29.0.0.c862b83


---

Updated gitPlus to 0.28.0.0.437a76d


---

Updated gitPlus to 0.27.5.0.b9f4a9a


---

Updated gitPlus to 0.27.5.0.b9f4a9a


---

Updated gitPlus to 0.27.3.0.618ec20


---

Updated gitPlus to 0.27.0.89


---
---

# [0.4.15.35](https://github.com/davidsowerby/changelog/tree/0.4.15.35) (2017-05-25)

## Summary

- Updated gitPlus to 0.26.3.88


## Issues closed
   None

## Detail

Updated gitPlus to 0.26.3.88


---
---

# [0.4.14.34](https://github.com/davidsowerby/changelog/tree/0.4.14.34) (2017-05-24)

## Summary

- Updated gitPlus to 0.26.2.87
- Updated gitPlus to 0.26.1.86
- Updated gitPlus to 0.4.12.32


## Issues closed
   None

## Detail

Updated gitPlus to 0.26.2.87


---

Updated gitPlus to 0.26.1.86


---

Updated gitPlus to 0.4.12.32


---
---

# [0.4.11.31](https://github.com/davidsowerby/changelog/tree/0.4.11.31) (2017-05-19)

## Summary

- Updated gitPlus to 0.25.0.84


## Issues closed
   None

## Detail

Updated gitPlus to 0.25.0.84


---
---

# [0.4.10.30](https://github.com/davidsowerby/changelog/tree/0.4.10.30) (2017-05-17)

## Summary

- Updated uk.q3c.build:gitplus:0.24.8.83
- Updated uk.q3c.build:gitplus:0.24.7.82
- Additional logging, update gitPlusto uk.q3c.build:gitplus:0.24.6.81


## Issues closed
   None

## Detail

Updated uk.q3c.build:gitplus:0.24.8.83


---

Updated uk.q3c.build:gitplus:0.24.7.82


---

Additional logging, update gitPlusto uk.q3c.build:gitplus:0.24.6.81


---
---

# [0.4.7.27](https://github.com/davidsowerby/changelog/tree/0.4.7.27) (2017-05-17)

## Summary

- GitPlus settings changed for generation to wiki.  Clone wiki if used, pull if clone exists
- Update gitplus to 0.24.5.80


## Issues closed
   None

## Detail

GitPlus settings changed for generation to wiki.  Clone wiki if used, pull if clone exists


---

Update gitplus to 0.24.5.80


---
---

# [0.4.5.25](https://github.com/davidsowerby/changelog/tree/0.4.5.25) (2017-05-16)

## Summary

- Fix [17](https://github.com/davidsowerby/changelog/issues/17) Current build references the branch
- reversed earlier change, made configuration a val property of ChangeLog
- Updated to uk.q3c.build:gitplus:0.24.4.79
- Exposed configuration in ChangeLog
- Update to uk.q3c.build:gitplus:0.24.3.78
- Fix [16](https://github.com/davidsowerby/changelog/issues/16) @JsonIgnore on object properties within configuration
- Update GitPlus to 0.24.1.76
- Fix [15](https://github.com/davidsowerby/changelog/issues/15) lateinit properties in configuration replaced wtih default values
- GitPlus to 0.24.0.75
- cleaned gitignore
- Kotlin updated to 1.1.2-2
- ChangeLog has configuration as var, not val.  ChangeLogConfiguration is data class
- Updated Kotlin, cleaned up .gitignore


## Issues closed

### Fixes
- [17](https://github.com/davidsowerby/changelog/issues/17) Current build displays incorrectly
 

### Enhancements
- [15](https://github.com/davidsowerby/changelog/issues/15) remove lateinit properties from configuration
- [16](https://github.com/davidsowerby/changelog/issues/16) Make configuration Jackson friendly
 


## Detail

Fix [17](https://github.com/davidsowerby/changelog/issues/17) Current build references the branch


---

reversed earlier change, made configuration a val property of ChangeLog

Kotlin does not recognise delegation correctly if it is changed after construction.  The configuration instance must therefore remain the same.  ChangeLogConfiguration.copyFrom(other) enables update from another ChangeLogConfiguration instance


---

Updated to uk.q3c.build:gitplus:0.24.4.79


---

Exposed configuration in ChangeLog


---

Update to uk.q3c.build:gitplus:0.24.3.78


---

Fix [16](https://github.com/davidsowerby/changelog/issues/16) @JsonIgnore on object properties within configuration

Kept to simply ignoring object properties.  There seems to be no value in providing object reconstruction, as only the property values are useful outside of Gradle


---

Update GitPlus to 0.24.1.76


---

Fix [15](https://github.com/davidsowerby/changelog/issues/15) lateinit properties in configuration replaced wtih default values


---

GitPlus to 0.24.0.75


---

cleaned gitignore


---

Kotlin updated to 1.1.2-2


---

ChangeLog has configuration as var, not val.  ChangeLogConfiguration is data class


---

Updated Kotlin, cleaned up .gitignore


---
---

# [0.3.1.12](https://github.com/davidsowerby/changelog/tree/0.3.1.12) (2016-12-30)

## Summary

- Publishing config added to build,gradle


## Issues closed
   None

## Detail

Publishing config added to build,gradle


---
---

# [0.3.1.11](https://github.com/davidsowerby/changelog/tree/0.3.1.11) (2016-12-24)

## Summary

- updated to latest version of GitPlus - tests modified for GitPlus API changes
- Documentation corrections
- Fix [10](https://github.com/davidsowerby/changelog/issues/10) Docs explain API Keys


## Issues closed

### Documentation
- [10](https://github.com/davidsowerby/changelog/issues/10) Explain location of API keys
 


## Detail

updated to latest version of GitPlus - tests modified for GitPlus API changes
automatically make wiki active if output target is the wiki
kotlin version updated


---

Documentation corrections


---

Fix [10](https://github.com/davidsowerby/changelog/issues/10) Docs explain API Keys


---
---

# [0.3.0.9](https://github.com/davidsowerby/changelog/tree/0.3.0.9) (2016-11-30)

## Summary

- Fix [6](https://github.com/davidsowerby/changelog/issues/6) ChangeLogFactory added
- Fix [9](https://github.com/davidsowerby/changelog/issues/9) Tidied up documentation


## Issues closed

### Tasks
- [6](https://github.com/davidsowerby/changelog/issues/6) Factory for non-Guice use
 

### Documentation
- [9](https://github.com/davidsowerby/changelog/issues/9) Layout of configuration example
 


## Detail

Fix [6](https://github.com/davidsowerby/changelog/issues/6) ChangeLogFactory added

`ChangeLogFactory.getInstance()` to enable instantiation without Guice


---

Fix [9](https://github.com/davidsowerby/changelog/issues/9) Tidied up documentation


---
---

# [0.2.0.7](https://github.com/davidsowerby/changelog/tree/0.2.0.7) (2016-11-29)

## Summary

- Fix [5](https://github.com/davidsowerby/changelog/issues/5) current build tag name is a property


## Issues closed

### Enhancements
- [5](https://github.com/davidsowerby/changelog/issues/5) Make 'current build' configurable
 


## Detail

Fix [5](https://github.com/davidsowerby/changelog/issues/5) current build tag name is a property

`currentBuildTagName`


---
---

# [0.1.0.6](https://github.com/davidsowerby/changelog/tree/0.1.0.6) (2016-11-29)

## Summary

- Fix [4](https://github.com/davidsowerby/changelog/issues/4) Documentation added


## Issues closed

### Documentation
- [4](https://github.com/davidsowerby/changelog/issues/4) Add user documentation
 


## Detail

Fix [4](https://github.com/davidsowerby/changelog/issues/4) Documentation added

Git clean removed from test as this will always fail until changes committed
Tests corrected for earlier changes to configuration


---
---

# [0.1.0.5](https://github.com/davidsowerby/changelog/tree/0.1.0.5) (2016-11-28)

## Summary

- Test modified to look at Git status
- First functional commit
- VersionHistoryBuilder and VersionRecord fully functional and tested
- Initial commit


## Issues closed
   None

## Detail

Test modified to look at Git status

Trying to get Git to ignore content of .idea folder


---

First functional commit

Core functionality working after redesign, and conversion to Kotlin


---

VersionHistoryBuilder and VersionRecord fully functional and tested


---

Initial commit

---
---

# [current build](https://github.com/davidsowerby/changelog/tree/) (2018-03-31)

## Summary

- Corrected version number
- Updated gitplus


## Issues closed
   None

## Detail

Corrected version number


---

Updated gitplus


---
---

# [0.7.1.0](https://github.com/davidsowerby/changelog/tree/0.7.1.0) (2018-03-30)

## Summary

- Updated kaytee plugin, this time to remove issue with integration tests
- Updated kaytee plugin
- Updated GitPlus and Kotlin


## Issues closed
   None

## Detail

Updated kaytee plugin, this time to remove issue with integration tests


---

Updated kaytee plugin


---

Updated GitPlus and Kotlin


---
---

# [0.7.0.0](https://github.com/davidsowerby/changelog/tree/0.7.0.0) (2017-09-26)

## Summary

- Fix [28](https://github.com/davidsowerby/changelog/issues/28) Loading from Jackson was incorrectly configured
- Fix [26](https://github.com/davidsowerby/changelog/issues/26) and Fix [24](https://github.com/davidsowerby/changelog/issues/24) Renamed configuration.outputFileSpec to outputDirectorySpec, config.branch is now a String, correct branch used for reading commits
- Fix [1](https://github.com/davidsowerby/changelog/issues/1) API calls reduced by storing issue data with the generated changelog.  Trial reduce generation from 86s to 12s


## Issues closed

### Fixes
- [24](https://github.com/davidsowerby/changelog/issues/24) Extract commits always uses 'develop' branch
- [28](https://github.com/davidsowerby/changelog/issues/28) cast error loading issue records
 

### Quality
- [26](https://github.com/davidsowerby/changelog/issues/26) config.outputFileSpec should be outputFileDir
 

### Enhancements
- [1](https://github.com/davidsowerby/changelog/issues/1) reduce API calls
 


## Detail

Fix [28](https://github.com/davidsowerby/changelog/issues/28) Loading from Jackson was incorrectly configured


---

Fix [26](https://github.com/davidsowerby/changelog/issues/26) and Fix [24](https://github.com/davidsowerby/changelog/issues/24) Renamed configuration.outputFileSpec to outputDirectorySpec, config.branch is now a String, correct branch used for reading commits

A remote branch is checked out if needed for commits, and not already present locally
Build quality gate enabled with thresholds deliberately set to fail


---

Fix [1](https://github.com/davidsowerby/changelog/issues/1) API calls reduced by storing issue data with the generated changelog.  Trial reduce generation from 86s to 12s

IssueRecords added.  Calls remote API only when issue not recorded locally.  Loads and saves issue data from/to file alongside the changelog. Configuration amended to allow disabling of this feature
FileLocator added. Separation of concerns


---
---

# [0.6.0.0](https://github.com/davidsowerby/changelog/tree/0.6.0.0) (2017-09-11)

## Summary

- See [21](https://github.com/davidsowerby/changelog/issues/21) All File type fields marked as @Transient and @JsonIgnore - these are context sensitive. GitPlus to 0.31.0.0 as it does the same


## Issues closed
   None

## Detail

See [21](https://github.com/davidsowerby/changelog/issues/21) All File type fields marked as @Transient and @JsonIgnore - these are context sensitive. GitPlus to 0.31.0.0 as it does the same


---
---

# [0.5.3.0](https://github.com/davidsowerby/changelog/tree/0.5.3.0) (2017-09-08)

## Summary

- Fix [22](https://github.com/davidsowerby/changelog/issues/22) Removed unnecessary Jackson dependencies,  updated GitPlus & some other dependencies


## Issues closed

### Quality
- [22](https://github.com/davidsowerby/changelog/issues/22) Jackson annotations unnecessary in build.gradle
 


## Detail

Fix [22](https://github.com/davidsowerby/changelog/issues/22) Removed unnecessary Jackson dependencies,  updated GitPlus & some other dependencies

GitPlus directed to use gradle.properties for API tokens etc
Gradle wrapper updated


---
---

# [0.5.2.0.1ec1c87](https://github.com/davidsowerby/changelog/tree/0.5.2.0.1ec1c87) (2017-07-24)

## Summary

- Fix [20](https://github.com/davidsowerby/changelog/issues/20) Updated GitPlus to 0.29.3.0.222ca19, which caused issue by throwing AssertionError not an exception
- update kaytee plugin to 0.15.2.0.  Removed redundant plugins (already provided by kaytee-plugin)
- Enable release (KayTee config)
- Fix [19](https://github.com/davidsowerby/changelog/issues/19) KayTee plugin applied
- Fix [18](https://github.com/davidsowerby/changelog/issues/18) Updated GitPlus
- Kotlin to 1.1.3-2


## Issues closed

### Fixes
- [20](https://github.com/davidsowerby/changelog/issues/20) Handle invalid issue references
 

### Tasks
- [18](https://github.com/davidsowerby/changelog/issues/18) Update gitplus uk.q3c.build:gitplus:0.29.2.0.d9c80c8
- [19](https://github.com/davidsowerby/changelog/issues/19) Apply KayTee plugin
 


## Detail

Fix [20](https://github.com/davidsowerby/changelog/issues/20) Updated GitPlus to 0.29.3.0.222ca19, which caused issue by throwing AssertionError not an exception


---

update kaytee plugin to 0.15.2.0.  Removed redundant plugins (already provided by kaytee-plugin)


---

Enable release (KayTee config)


---

Fix [19](https://github.com/davidsowerby/changelog/issues/19) KayTee plugin applied


---

Fix [18](https://github.com/davidsowerby/changelog/issues/18) Updated GitPlus


---

Kotlin to 1.1.3-2


---
---

# [0.4.20.0](https://github.com/davidsowerby/changelog/tree/0.4.20.0) (2017-06-26)

## Summary

- Updated gitPlus to 0.29.0.0.c862b83
- Updated gitPlus to 0.28.0.0.437a76d
- Updated gitPlus to 0.27.5.0.b9f4a9a
- Updated gitPlus to 0.27.5.0.b9f4a9a
- Updated gitPlus to 0.27.3.0.618ec20
- Updated gitPlus to 0.27.0.89


## Issues closed
   None

## Detail

Updated gitPlus to 0.29.0.0.c862b83


---

Updated gitPlus to 0.28.0.0.437a76d


---

Updated gitPlus to 0.27.5.0.b9f4a9a


---

Updated gitPlus to 0.27.5.0.b9f4a9a


---

Updated gitPlus to 0.27.3.0.618ec20


---

Updated gitPlus to 0.27.0.89


---
---

# [0.4.15.35](https://github.com/davidsowerby/changelog/tree/0.4.15.35) (2017-05-25)

## Summary

- Updated gitPlus to 0.26.3.88


## Issues closed
   None

## Detail

Updated gitPlus to 0.26.3.88


---
---

# [0.4.14.34](https://github.com/davidsowerby/changelog/tree/0.4.14.34) (2017-05-24)

## Summary

- Updated gitPlus to 0.26.2.87
- Updated gitPlus to 0.26.1.86
- Updated gitPlus to 0.4.12.32


## Issues closed
   None

## Detail

Updated gitPlus to 0.26.2.87


---

Updated gitPlus to 0.26.1.86


---

Updated gitPlus to 0.4.12.32


---
---

# [0.4.11.31](https://github.com/davidsowerby/changelog/tree/0.4.11.31) (2017-05-19)

## Summary

- Updated gitPlus to 0.25.0.84


## Issues closed
   None

## Detail

Updated gitPlus to 0.25.0.84


---
---

# [0.4.10.30](https://github.com/davidsowerby/changelog/tree/0.4.10.30) (2017-05-17)

## Summary

- Updated uk.q3c.build:gitplus:0.24.8.83
- Updated uk.q3c.build:gitplus:0.24.7.82
- Additional logging, update gitPlusto uk.q3c.build:gitplus:0.24.6.81


## Issues closed
   None

## Detail

Updated uk.q3c.build:gitplus:0.24.8.83


---

Updated uk.q3c.build:gitplus:0.24.7.82


---

Additional logging, update gitPlusto uk.q3c.build:gitplus:0.24.6.81


---
---

# [0.4.7.27](https://github.com/davidsowerby/changelog/tree/0.4.7.27) (2017-05-17)

## Summary

- GitPlus settings changed for generation to wiki.  Clone wiki if used, pull if clone exists
- Update gitplus to 0.24.5.80


## Issues closed
   None

## Detail

GitPlus settings changed for generation to wiki.  Clone wiki if used, pull if clone exists


---

Update gitplus to 0.24.5.80


---
---

# [0.4.5.25](https://github.com/davidsowerby/changelog/tree/0.4.5.25) (2017-05-16)

## Summary

- Fix [17](https://github.com/davidsowerby/changelog/issues/17) Current build references the branch
- reversed earlier change, made configuration a val property of ChangeLog
- Updated to uk.q3c.build:gitplus:0.24.4.79
- Exposed configuration in ChangeLog
- Update to uk.q3c.build:gitplus:0.24.3.78
- Fix [16](https://github.com/davidsowerby/changelog/issues/16) @JsonIgnore on object properties within configuration
- Update GitPlus to 0.24.1.76
- Fix [15](https://github.com/davidsowerby/changelog/issues/15) lateinit properties in configuration replaced wtih default values
- GitPlus to 0.24.0.75
- cleaned gitignore
- Kotlin updated to 1.1.2-2
- ChangeLog has configuration as var, not val.  ChangeLogConfiguration is data class
- Updated Kotlin, cleaned up .gitignore


## Issues closed

### Fixes
- [17](https://github.com/davidsowerby/changelog/issues/17) Current build displays incorrectly
 

### Enhancements
- [15](https://github.com/davidsowerby/changelog/issues/15) remove lateinit properties from configuration
- [16](https://github.com/davidsowerby/changelog/issues/16) Make configuration Jackson friendly
 


## Detail

Fix [17](https://github.com/davidsowerby/changelog/issues/17) Current build references the branch


---

reversed earlier change, made configuration a val property of ChangeLog

Kotlin does not recognise delegation correctly if it is changed after construction.  The configuration instance must therefore remain the same.  ChangeLogConfiguration.copyFrom(other) enables update from another ChangeLogConfiguration instance


---

Updated to uk.q3c.build:gitplus:0.24.4.79


---

Exposed configuration in ChangeLog


---

Update to uk.q3c.build:gitplus:0.24.3.78


---

Fix [16](https://github.com/davidsowerby/changelog/issues/16) @JsonIgnore on object properties within configuration

Kept to simply ignoring object properties.  There seems to be no value in providing object reconstruction, as only the property values are useful outside of Gradle


---

Update GitPlus to 0.24.1.76


---

Fix [15](https://github.com/davidsowerby/changelog/issues/15) lateinit properties in configuration replaced wtih default values


---

GitPlus to 0.24.0.75


---

cleaned gitignore


---

Kotlin updated to 1.1.2-2


---

ChangeLog has configuration as var, not val.  ChangeLogConfiguration is data class


---

Updated Kotlin, cleaned up .gitignore


---
---

# [0.3.1.12](https://github.com/davidsowerby/changelog/tree/0.3.1.12) (2016-12-30)

## Summary

- Publishing config added to build,gradle


## Issues closed
   None

## Detail

Publishing config added to build,gradle


---
---

# [0.3.1.11](https://github.com/davidsowerby/changelog/tree/0.3.1.11) (2016-12-24)

## Summary

- updated to latest version of GitPlus - tests modified for GitPlus API changes
- Documentation corrections
- Fix [10](https://github.com/davidsowerby/changelog/issues/10) Docs explain API Keys


## Issues closed

### Documentation
- [10](https://github.com/davidsowerby/changelog/issues/10) Explain location of API keys
 


## Detail

updated to latest version of GitPlus - tests modified for GitPlus API changes
automatically make wiki active if output target is the wiki
kotlin version updated


---

Documentation corrections


---

Fix [10](https://github.com/davidsowerby/changelog/issues/10) Docs explain API Keys


---
---

# [0.3.0.9](https://github.com/davidsowerby/changelog/tree/0.3.0.9) (2016-11-30)

## Summary

- Fix [6](https://github.com/davidsowerby/changelog/issues/6) ChangeLogFactory added
- Fix [9](https://github.com/davidsowerby/changelog/issues/9) Tidied up documentation


## Issues closed

### Tasks
- [6](https://github.com/davidsowerby/changelog/issues/6) Factory for non-Guice use
 

### Documentation
- [9](https://github.com/davidsowerby/changelog/issues/9) Layout of configuration example
 


## Detail

Fix [6](https://github.com/davidsowerby/changelog/issues/6) ChangeLogFactory added

`ChangeLogFactory.getInstance()` to enable instantiation without Guice


---

Fix [9](https://github.com/davidsowerby/changelog/issues/9) Tidied up documentation


---
---

# [0.2.0.7](https://github.com/davidsowerby/changelog/tree/0.2.0.7) (2016-11-29)

## Summary

- Fix [5](https://github.com/davidsowerby/changelog/issues/5) current build tag name is a property


## Issues closed

### Enhancements
- [5](https://github.com/davidsowerby/changelog/issues/5) Make 'current build' configurable
 


## Detail

Fix [5](https://github.com/davidsowerby/changelog/issues/5) current build tag name is a property

`currentBuildTagName`


---
---

# [0.1.0.6](https://github.com/davidsowerby/changelog/tree/0.1.0.6) (2016-11-29)

## Summary

- Fix [4](https://github.com/davidsowerby/changelog/issues/4) Documentation added


## Issues closed

### Documentation
- [4](https://github.com/davidsowerby/changelog/issues/4) Add user documentation
 


## Detail

Fix [4](https://github.com/davidsowerby/changelog/issues/4) Documentation added

Git clean removed from test as this will always fail until changes committed
Tests corrected for earlier changes to configuration


---
---

# [0.1.0.5](https://github.com/davidsowerby/changelog/tree/0.1.0.5) (2016-11-28)

## Summary

- Test modified to look at Git status
- First functional commit
- VersionHistoryBuilder and VersionRecord fully functional and tested
- Initial commit


## Issues closed
   None

## Detail

Test modified to look at Git status

Trying to get Git to ignore content of .idea folder


---

First functional commit

Core functionality working after redesign, and conversion to Kotlin


---

VersionHistoryBuilder and VersionRecord fully functional and tested


---

Initial commit

---
---
