# Unreleased

# 1.6.0

* Update to Discourse on AWS by FOSSonCloud pattern 1.6.0 (Discourse v2026.7.8, ESR, was v2026.7.7). See the pattern CHANGELOG: https://github.com/ordinaryexperts/aws-marketplace-oe-patterns-discourse/blob/main/CHANGELOG.md
* Update `template_url` to the Marketplace-hosted 1.6.0 template
* **Upgrading an existing stack:** take a snapshot of the Aurora cluster (or a Discourse backup) first. Updating creates a new Auto Scaling group whose instance builds the new Discourse container (about 20-30 minutes) and runs the database migrations, while the old instance keeps serving; the migrations can't be undone by a rollback
* The base image is now Debian 13 instead of Ubuntu 24.04; the SSH user for `asg_key_name` is now `admin` (was `ubuntu`). Session Manager access is unchanged
* Discourse now uses libvips as its only image processor, and no longer processes HEIC/HEIF images on the server. The new base image no longer includes ImageMagick, so check that any third-party plugins in `plugin_commands_list` don't call `convert` or `magick`
* No module variable or output changes (the template only renames its AMI parameter to `AsgAmiIdv160`, which the module leaves at its default)

# 1.5.2

* Update to Discourse on AWS by FOSSonCloud pattern 1.5.2.
* Security fix: credentials no longer leak into CloudWatch logs, and the system log group now retains logs for 90 days.
* Existing deployments should review the pattern's CHANGELOG for remediation steps (credential rotation and log cleanup): https://github.com/ordinaryexperts/aws-marketplace-oe-patterns-discourse/blob/main/CHANGELOG.md

# 1.5.1

* Update to Discourse on AWS by FOSSonCloud pattern 1.5.1.

# 1.5.0

* Update to Discourse on AWS by FOSSonCloud pattern 1.5.0.

# 1.4.2

* Update to Discourse on AWS by FOSSonCloud pattern 1.4.2.

# 1.4.1

* Update to Discourse on AWS by FOSSonCloud pattern 1.4.1.

# 1.4.0

* Update to Discourse on AWS by FOSSonCloud pattern 1.4.0.

# 1.2.0

* Initial release of the Terraform module wrapping the Discourse on AWS by FOSSonCloud pattern (Discourse Pattern 1.2.0 / Discourse v2026.3.0).
