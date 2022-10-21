#### Setup
0. Download
    - 도커 컨테이너가 없는 경우, 만들어준다.
        ```bash
        docker run -it -v '[서버 내 디렉토리]:[컨테이너 내 디렉토리]' --memory="512G" --cpus=128 --name [본인이름_컨테이너명] snuhbmi/preproc
        ```
    - sample data와 reference를 다운받고 압축을 풀어준다.
        ```bash
        wget https://www.dropbox.com/s/695b6dh232vnfnj/sample-data.tar.gz
        tar -xvf sample-data.tar.gz && rm sample-data.tar.gz
        ```
    - Snakemake 파일들을 data 폴더와 generef 폴더가 있는 디렉토리(sample-data)에 다운 받는다.
        ```bash
        cd sample-data
        svn checkout https://github.com/bmi-rna-pipeline/bulk-rnaseq-preproc/trunk/workflow
        svn checkout https://github.com/bmi-rna-pipeline/bulk-rnaseq-preproc/trunk/scripts
        ```
1. Data setup
    - “data” 폴더를 보면 샘플 데이터가 포함되어 있다.
        - 샘플 데이터는 Saccharomyces cerevisiae (yeast) fastq파일로, **[GSE212193](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE212193)**의 일부 데이터이다.
        - wt_KOH_ls_y3 샘플의 read 1과 2, wt_ctrl_ls_y1 샘플의 read 1과 2가 있는 PE 데이터이다.
    - 먼저, “data” 폴더를 확인하고, fastq.gz/fq.gz/fastq/fq 파일인지 확인한다.
            
        - 만약 read 1과 2가 각각 “_1”과 “_2”로 끝나지 않으면, 바꿔주어야 한다. 
        투토리얼 샘플 데이터는 “_r1”, “_r2”의 형식이기 때문에, 아래와 같이 바꾼다.
            
            ```bash
            rename "s/_r1.fastq/_1.fastq/" *.fastq
            rename "s/_r2.fastq/_2.fastq/" *.fastq
            ```
            

2. Reference files setup
    - 투토리얼 샘플의 “genome” 폴더를 보면 Saccharomyces cerevisiae (yeast)에 대한 fasta 파일과 gtf 파일이 포함되어있다.
    - 투토리얼 샘플 reference 파일들은 gz로 압축되어있기 때문에, 압축을 풀어준다.
        
        ```bash
        cd genome
        gunzip *
        ```

3. Config 파일 setup
    - config.yaml 파일을 확인해, 수정할 항목을 수정하여 저장한다 (chmod으로 권한 수정을 해야할수도 있다).
        - stranded: True or False로 설정 (투토리얼 샘플 데이터는 True).
        - ends: PE 또는 SE로 설정 (투토리얼 샘플 데이터는 PE).
        - extension: Raw file의 확장자 (투토리얼 샘플 데이터는 fastq).

#### Snakemake 실행
Snakemake 실행
- Conda environment를 실행해준다.
    ```bash
    conda activate bmipreproc
    ```

- Working directory에 cd 해준다. 투토리얼은 sample-data 폴더에 cd되어있으면 된다.
    
    ```bash
    cd sample-data
    ```

- Snakemake 실행 전에 scripts 폴더의 파일들을 실행해준다.
    ```bash
    python ./scripts/ref.py
    python ./scripts/sample-sheet.py
    ```

- 일단, dry run을 실행해주어, 코드나 파일명에 문제가 없는지 확인한다. 만약 여기서 에러가 난다면, data 폴더와 generef 폴더의 파일들의 확장자와 형식을 다시 확인한다.
    
    ```bash
    snakemake -n
    ```
    
- Dry run이 정상적으로 진행된다면, core 수를 정해서 snakemake를 실행해준다.
    - 전체실행
        
        ```bash
        snakemake --cores 2
        ```
        
    - 각 툴 실행 예시
        
        ```bash
        # run fastqc
        snakemake fastqc --cores 2
        
        # run trimmomatic for PE
        snakemake trimPE --cores 2
        
        # run STAR
        snakemake star --cores 2
        ```
        
        - 만약 순서대로 진행하지 않은 경우, snakemake에서 필요한 rule을 먼저 실행한다. 예를 들어, rsem rule을 실행했는데 “star” 폴더에 필요한 파일들이 없는 경우, star rule이 먼저 실행 된다.
    - snakemake 정지 혹은 오류 후, `--rerun-incomplete` 옵션을 사용하여 다시 진행할 수 있다.
        
        ```bash
        # run full pipeline
        snakemake --cores 2 --rerun-incomplete
        
        # or run one rule of pipeline
        snakemake rsem --cores 2 --rerun-incomplete
        ```

