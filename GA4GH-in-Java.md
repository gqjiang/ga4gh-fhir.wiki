
## Maven

```xml
<!-- https://mvnrepository.com/artifact/io.protostuff/protostuff-parser -->
<dependency>
    <groupId>io.protostuff</groupId>
    <artifactId>protostuff-parser</artifactId>
    <version>2.1.15</version>
</dependency>

```

## Useful Links

* https://github.com/protostuff/protostuff-compiler


## proto compiler

```xml

R5089341:ga4gh m005994$ ./protoc -I=/Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh --java_out=/Users/m005994/Documents/ga4gh/java /Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh/allele_annotations.proto
R5089341:ga4gh m005994$ ./protoc -I=/Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh --java_out=/Users/m005994/Documents/ga4gh/java /Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh/bio_metadata.proto
R5089341:ga4gh m005994$ ./protoc -I=/Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh --java_out=/Users/m005994/Documents/ga4gh/java /Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh/genotype_phenotype.proto
R5089341:ga4gh m005994$ ./protoc -I=/Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh --java_out=/Users/m005994/Documents/ga4gh/java /Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh/metadata.proto
R5089341:ga4gh m005994$ ./protoc -I=/Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh --java_out=/Users/m005994/Documents/ga4gh/java /Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh/reads.proto
R5089341:ga4gh m005994$ ./protoc -I=/Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh --java_out=/Users/m005994/Documents/ga4gh/java /Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh/references.proto
R5089341:ga4gh m005994$ ./protoc -I=/Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh --java_out=/Users/m005994/Documents/ga4gh/java /Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh/rna_quantification.proto
R5089341:ga4gh m005994$ ./protoc -I=/Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh --java_out=/Users/m005994/Documents/ga4gh/java /Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh/sequence_annotations.proto
R5089341:ga4gh m005994$ ./protoc -I=/Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh --java_out=/Users/m005994/Documents/ga4gh/java /Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh/sequence_annotation_service.proto
R5089341:ga4gh m005994$ ./protoc -I=/Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh --java_out=/Users/m005994/Documents/ga4gh/java /Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh/rna_quantification_service.proto
R5089341:ga4gh m005994$ ./protoc -I=/Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh --java_out=/Users/m005994/Documents/ga4gh/java /Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh/reference_service.proto
R5089341:ga4gh m005994$ ./protoc -I=/Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh --java_out=/Users/m005994/Documents/ga4gh/java /Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh/read_service.proto
R5089341:ga4gh m005994$ ./protoc -I=/Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh --java_out=/Users/m005994/Documents/ga4gh/java /Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh/metadata_service.proto
R5089341:ga4gh m005994$ ./protoc -I=/Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh --java_out=/Users/m005994/Documents/ga4gh/java /Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh/genotype_phenotype_service.proto
R5089341:ga4gh m005994$ ./protoc -I=/Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh --java_out=/Users/m005994/Documents/ga4gh/java /Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh/bio_metadata_service.proto
R5089341:ga4gh m005994$ ./protoc -I=/Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh --java_out=/Users/m005994/Documents/ga4gh/java /Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh/allele_annotation_service.proto
R5089341:ga4gh m005994$ ./protoc -I=/Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh --java_out=/Users/m005994/Documents/ga4gh/java /Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/ga4gh/variant_service.proto
R5089341:ga4gh m005994$ ./protoc -I=/Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/include/google/api --java_out=/Users/m005994/Documents/ga4gh/java /Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/include/google/api/annotations.proto
R5089341:ga4gh m005994$ ./protoc -I=/Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/include/google/api --java_out=/Users/m005994/Documents/ga4gh/java /Users/m005994/Documents/ga4gh/protoc-3.3.0-osx-x86_64/include/google/api/http.proto







```
