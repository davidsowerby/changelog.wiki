
# Change Log for changelog


# [0.7.1.0](https://github.com/davidsowerby/changelog/tree/) (2018-03-30)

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
