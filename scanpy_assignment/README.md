# Scanpy 분석 과제 (brain_small.h5ad)

`scanpy_assignment.ipynb` 하나에 과제 전체가 들어 있다.

| 과제 항목 | 노트북 |
|---|---|
| uv 가상환경에 Scanpy, scvi-tools 설치 | §0 (`pyproject.toml`, `uv.lock`) |
| Scanpy 튜토리얼에 따른 세포 품질 지표 시각화 | §2 |
| UMAP / densMAP, 같은 Leiden 군집(해상도 1.5)을 같은 색으로 | §4 |
| 군집별 표지 유전자 5개 dot plot | §5 |
| 라벨 있는 뇌 참조 데이터로 scANVI 학습 | §6 |
| brain_small 세포를 참조 공간에 매핑, 예측 세포 유형을 UMAP에 표시 | §7 |

## 실행

```bash
cd scanpy_assignment
uv sync
uv run python -m ipykernel install --user --name scanpy-assignment --display-name "scanpy-assignment (uv)"
# brain_small.h5ad 경로: 기본값은 수업 서버 경로, 다르면 환경변수로 지정
# (강의 자료 페이지: https://public.pnucolab.com/bioinfo-lecture/scrnaseq/brain_small.h5ad)
export BRAIN_SMALL=/bce/lectures/2025-bioinformatics/data/scrnaseq/brain_small.h5ad
uv run jupyter nbconvert --to notebook --execute --inplace scanpy_assignment.ipynb \
    --ExecutePreprocessor.timeout=3000 --ExecutePreprocessor.kernel_name=scanpy-assignment
```

CPU 기준으로 실행 시간은 약 15~30분이다(scVI/scANVI 학습이 대부분).

## 참고

- brain_small은 CELLxGENE 형식이라 `var_names`가 Ensembl ID다. MT/RP/HB 유전자는 `var['feature_name']`으로 찾는다.
- scanpy 1.13의 `sc.tl.umap`에는 densMAP 옵션이 없다. 그래서 같은 PCA(50)·이웃 수(15)로 umap-learn `UMAP(densmap=True)`를 실행해 `obsm['X_densmap']`에 저장한다.
- scANVI 참조 데이터는 CZ CELLxGENE Census `2025-01-30`의 사람 배측 선조체 snRNA-seq(dataset `c893ddc3-f25b-45e2-8c9e-155918b4261c`)다. 쿼리와 겹치는 세포(`observation_joinid`)와 공여자는 참조에서 뺀다. 첫 실행 때 `data/`에 캐시한다.

## 실행 결과 (제출본)

`scanpy_assignment.ipynb`와 `scanpy_assignment.html`은 실제 `brain_small.h5ad`(강의 자료 페이지에서 받음, SHA-256 `57ffb6b1…89e9c4`)로 실행한 결과다.
- 9,885 핵 중 doublet 6개를 빼고 9,879 핵을 분석했고, Leiden(해상도 1.5) 군집은 24개다.
- scANVI 참조 매핑의 원래 `cell_type` 대비 일치도는 0.998이다. 참조가 같은 연구·같은 공여자라 낙관적인 값이다(노트북 §6, §8 참고).
