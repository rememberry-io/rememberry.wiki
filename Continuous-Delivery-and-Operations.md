# Staging Environment CI/CD Pipeline
While there are separate workflows for the frontend and backend folder the general sequence is the same.
# CI Pipeline
<img width="800" src="https://github.com/rememberry-io/rememberry/assets/47634664/122e0ce8-99d5-47c7-b1bc-a42191d7a3f8">
<br>

# CD Pipeline
<img width="800" src="https://github.com/rememberry-io/rememberry/assets/47634664/8167203b-735b-4cb4-b476-883d4fa7159f">

# Checklist:
- [x] introduce git pre-commit so the developers have to format on commit 
 - changed to only fail ci when formatting fails
- [x] make deployment on staging environment continuous (on every pull-request merge deploy in kube cluster)
- [ ] create production pipeline (keep that tag based)
- [x] run integration pipeline before deploying (if something was pushed on master directly)
 - changed to only run test and formatting (in case something was pushed to master)
- [ ] implement actual test that get executed on workflow run
- [ ] improve caching for quicker action runner (maybe self host runner in kube cluster)
