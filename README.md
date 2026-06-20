# Pipeline de Ensamblaje y Anotación Genómica Fúngica

Este flujo de trabajo detalla los pasos para el procesamiento de datos crudos de secuenciación (Illumina), ensamblaje *de novo* y la anotación estructural y funcional de genomas eucariotas utilizando `funannotate2`.

## Requisitos Previos
Asegúrate de tener instaladas las siguientes herramientas en tu entorno (recomendado vía Miniconda/Mamba en Linux):
- `fastp`
- `SPAdes`
- `funannotate2`
- `ezaai`

---

## 1. Control de Calidad (QC) de Lecturas
Eliminación de adaptadores y filtrado de lecturas de baja calidad a partir de los datos crudos.

```bash
fastp -i reads_R1.fastq.gz -I reads_R2.fastq.gz \
      -o clean_R1.fastq.gz -O clean_R2.fastq.gz \
      --html report.html --thread 8
```

## 2. Ensamblaje *De Novo*
Reconstrucción del genoma utilizando las lecturas limpias.

```bash
spades.py -1 clean_R1.fastq.gz -2 clean_R2.fastq.gz \
          -o spades_output/ --careful -t 16
```
> *Nota: Si ya se cuenta con un genoma ensamblado en formato FASTA, omitir los pasos 1 y 2.*

## 3. Limpieza y Ordenado del Ensamblaje
Este comando unificado de `funannotate2` elimina contigs duplicados, ordena por tamaño y estandariza los encabezados FASTA.

```bash
funannotate2 clean -i spades_output/scaffolds.fasta -o genome_cleaned.fasta
```

## 4. Predicción de Modelos de Genes
Anotación estructural (*ab initio*). Durante este paso, `funannotate2` realiza automáticamente el *soft-masking* de secuencias repetitivas antes de predecir las coordenadas de los genes.

```bash
funannotate2 predict -i genome_cleaned.fasta \
                     -o funannotate_predict_out/ \
                     --species "Neoconiochaeta uanlii" \
                     --cpus 16
```

## 5. Anotación Funcional
Asignación de funciones biológicas, dominios Pfam y ontologías a los modelos de genes predichos en el paso anterior.

```bash
funannotate2 annotate -i funannotate_predict_out/ \
                      -o funannotate_annotate_out/ \
                      --cpus 16
```

## 6. Análisis Complementarios (Downstream)

Una vez obtenidos los archivos genómicos y de anotación finales (ej. `.gff3`, `.gbk`), se pueden ejecutar análisis específicos:

### Búsqueda de Metabolitos Secundarios
Emplear los archivos de salida genómicos en **fungiSMASH** para la localización e identificación de clústers de genes biosintéticos (BGCs).

### Cálculo de Identidad de Especie (Average Amino Acid Identity)
Para comparaciones genómicas e inferencia de límites de especie utilizando **EzAAI**:

```bash
ezaai calculate -i database/ -j database/
```
