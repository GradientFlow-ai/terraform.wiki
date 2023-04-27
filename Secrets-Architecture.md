This is complicated enough to be worthy of the name "architecture" but also not all that complicated, once figured out.

We are using a simplistic structure right now. A GPG key is manually set as an environment variable on the Terraform repository on GitHub. The GH runner then uses that key to decrypt the TF state file and the TF secrets file.

The secrets file contains pretty much everything else needed. The GH runner doesn't need any other secrets at the moment (they would be set on the TF repo if necessary). Terraform reads in all the secrets from the `secrets.auto.tfvars`file, and then Terraform sets them on all the repos as needed.

Within that secrets file, the AWS key and access key which Terraform uses were written in manually. However, as you can see, the Vercel AWS keys are set by Terraform, directly from the AWS user created by Terraform. This latter pattern is the goal, wherever possible.

### Adding a Secret in Terraform
1. Add to the secrets file
2. Define it in `variables.tf` in root
3. If giving to a submodule (like you're setting as an env var somewhere), pass it in to the submodule
4. Add an empty variable in the submodule file
5. Add it as a resource wherever you want it (again, as an env var).

Maybe we can investigate TerraGrunt to reduce verbosity.