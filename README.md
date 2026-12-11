# nanotax test datasets

Test data for [nanotax](https://github.com/catg-umag/nanotax), laid out like [nf-core/test-datasets](https://github.com/nf-core/test-datasets): one branch per pipeline, read through `params.pipelines_testdata_base_path`.

- `testdata/P*.fastq.gz`: four small nanopore 16S samples.
- `testdata/*.csv`: sample, metadata, marker and reference sheets; paths in them are relative to the sheet.
- `testdata/reference_mini.tar.gz`: an MMseqs2 database of 40 sequences drawn from NCBI 16S.
- `testdata/reference_emu_mini.tar.gz`: an EMU database of 40 taxa drawn from EMU's SILVA database.
