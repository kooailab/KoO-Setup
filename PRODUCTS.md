# Product packages and future updates

Commercial products are delivered as individual ZIPs through authorized access.
Each standalone ZIP contains koo-product.json with schema koo-product/1, version,
requirements, public-node repository commits, original KoO nodes, model download
sources and SHA-256 digests, workflows, notices, acknowledgements and file_checksums.
The entire file list must match. The embedded manifest excludes itself from its
file hashes; Setup computes the complete ZIP hash on import for installation and
later repair. These integrity checks do not authenticate an unsigned publisher.
The user confirms the source, without licence activation or developer credentials.

Future commercial updates can use versioned descriptors, HTTPS payload sources
and signed catalogs already supported by Setup. Only public metadata and pinned
descriptor hashes belong in public catalogs. Commercial payload URLs must remain
behind authorized distribution. Patreon OAuth, R2 and licence servers are not
provisioned. The public update.json describes the Setup binary only. Setup itself
checks the official GitHub Releases API for stable Windows ZIP and checksum assets.

Only lawfully authorized dependencies should be downloaded. Dependency origin
and licence terms are declared in the private product manifest; no weight files
are embedded in a product ZIP. This architecture alone does not remove model
territorial restrictions or resolve derivative-work questions.
