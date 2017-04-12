# Monolith reference

Monolith is a Munki server. You need to have a Munki repository. With Monolith you will be able to assemble manifests, enroll your client, monitor all requests, and configure osquery and santa.

## Configuration examples:

To activate monolith, you need to add a `zentral.contrib.monolith` section to the `apps` section in `base.json`.

### Local repository with osquery optional enrollment

The Munki repository is on the same server as Zentral. Only osquery is proposed for enrollment. The Munki enrollment is always enabled. `munkitools_core` and `osquery` are present in your repository.

```json
{
"zentral.contrib.monolith": {
  "enrollment_package_builders": {
    "zentral.contrib.munki.osx_package.builder.MunkiZentralEnrollPkgBuilder": {
      "update_for": "munkitools_core",
      "optional": false
    },
    "zentral.contrib.osquery.osx_package.builder.OsqueryZentralEnrollPkgBuilder": {
      "update_for": "osquery",
      "optional": true
    }
  },
  "munki_repository": {
    "backend": "zentral.contrib.monolith.repository_backends.local",
    "root": "/var/lib/munki/repo"
  }
}
```

### S3 repository with santa optional enrollment

The Munki repository is in a S3 bucket. Only santa is proposed for enrollment. The Munki enrollment is always enabled. `munkitools_core` and `santa` are present in your repository.

```json
{
"zentral.contrib.monolith": {
  "enrollment_package_builders": {
    "zentral.contrib.munki.osx_package.builder.MunkiZentralEnrollPkgBuilder": {
      "update_for": "munkitools_core",
      "optional": false
    },
    "zentral.contrib.santa.osx_package.builder.SantaZentralEnrollPkgBuilder": {
      "update_for": "santa",
      "optional": true
    }
  },
  "munki_repository": {
    "backend": "zentral.contrib.monolith.repository_backends.s3",
    "aws_access_key_id": "AAAAAAAAAAAAAAAAAAAA",
    "aws_secret_access_key": "SECRET",
    "bucket": "monolith-acme",
    "signature_version": "s3v4",
    "region_name": "eu-central-1",
    "prefix": "path_to_repo_root_in_bucket"
  }
}
```

## Repository sync

Once the monolith app is configured and Zentral reloaded, go to Zentral. There is a new `Monolith` menu, with a `Webhook` sub-menu. Click on it. You will see a `curl` command line that you can use to trigger a repository sync. During a sync, monolith will import all the available [pkginfo files](https://github.com/munki/munki/wiki/Glossary#info-file-or-pkginfo-file), their [catalogs](https://github.com/munki/munki/wiki/Glossary#catalog), categories, and make them available to the app.

## Build a manifest

### Create a manifest

In monolith, there is one master manifest per business unit. To create one, to to `Monolith > Manifest` and click on `Create`. Only the existing business units available for API access are listed in the form. If you haven't got one already, go to `Inventory > Business unit` to create one and click on `Enable API enrollment` to prepare it for monolith (or other forms of enrollments in Zentral).

### Add catalogs

Once you have created a manifest, add catalogs to it. You can add tags to a catalog to make it available only to the machines carrying the tags. For example, machines with the `dev` tag can have access to the `development` catalog (linked to the manifest with the `dev`tag), other machines only to the `production` catalog (linked to the manifest without any tags.) This is a great way to test releases progressively.

### Add automatic enrollments

Depending on your configuration, you will have the possibility to add enrollment packages. If you have configured monolith following the second configuration example, you can now add multiple santa enrollment package, with different configurations. One could have a santa in [MONITOR](https://github.com/google/santa/wiki/Configuration#clientmode) mode, per default, on the whole fleet, and in [LOCKDOWN](https://github.com/google/santa/wiki/Configuration#clientmode) mode on a subset of machines carrying a certain combination of tags.


### Add software

You can now add software to your manifest. With monolith, we have decided to only allow software to be added in sub-manifests. Go to `Monolith > Sub-Manifest` to create your first manifest, say `Optional browsers`. Click on `Add > Repository package` to add repository packages to it. If you click on `Add > Configuration profile or package` you will be able to upload directly a configuration profile or package to zentral and zentral will distribute it without touching your repository. You can also directly enter a script    with `Add > Script`. Scripts will be [executed by munki](https://github.com/munki/munki/wiki/Managing-Printers-With-Munki#nopkg-method) directly.

Once you have a sub-manifest, add it to the manifest (from the manifest, click on `Add` in the sub-manifest section. If you pick some tags, only the machine carrying the tags will get it.
