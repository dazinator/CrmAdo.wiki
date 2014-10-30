The version numbering strategy I will use for my NuGet packages will be what I am dubbing "almost semver".

I am going to use Major.Minor.BuildNumber instead of semver's Major.Minor.Patch

This is because NuGet doesn't support semver's "build numbers" for released packages, it only supports pre-release labels and I don't want to produce pre-release nuget packages.

So, the important difference between my "Almost SemVer" and SemVer is that I am going to substitute the "Patch" number for the build number. Obviously the build number cannot be reset (always increments).

Therefore my NuGet package version numbers will look like:

* 1.0.1
* 1.0.2
* 1.1.3
* 1.1.4
* 2.0.5
* 2.0.6
* 2.1.7

Note the third digit which in SemVer would ordinarily be the Patch version - but in my case is actually the Build Number. In SemVer it would normally be reset to 0 whenever the Major or Minor digit was incremented but in my case it is always incrementing from version to version.

Pro's: Most of the time, I don't have to worrk about manually incrementing package version numbers - a newer build will always produce an incremental package version number with no effort on my part. However I still have to remember to manually increment the Major / Minor numbers appropriately to convey the necessary semantics to consumers about breaking changes (Major), or new backwards compatible features (Minor).

Cons: People may be a little confused if they see that the 3rd digit doesn't ever reset. 

In my opininion I feel the pro's outweigh the cons.

