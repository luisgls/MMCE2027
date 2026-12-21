# RNA Velocity — Additional Resources

## Key papers

- **La Manno et al. (2018) — [RNA velocity of single cells](https://doi.org/10.1038/s41586-018-0414-6).** Introduction of RNA velocity and the steady-state model.

- **Bergen et al. (2020) — [Generalizing RNA velocity to transient cell states through dynamical modeling](https://doi.org/10.1038/s41587-020-0591-3).** Extension to a dynamical model that relaxes the steady-state assumption.

- **Gayoso et al. (2024) — [Deep generative modeling of transcriptional dynamics for RNA velocity analysis in single cells](https://doi.org/10.1038/s41592-023-01994-w).** A probabilistic deep generative model for RNA velocity inference and uncertainty quantification.

## Practical resources

- **[Single-cell best practices](https://www.sc-best-practices.org/):** A comprehensive guide to single-cell data analysis. Pay particular attention to the sections on data basics, preprocessing, clustering, annotation, and RNA velocity.

- **[velocyto](https://velocyto.org/):** Original RNA velocity implementation and tools for quantifying spliced and unspliced RNA (La Manno et al., 2018).

- **[scVelo](https://scvelo.readthedocs.io/en/stable/api.html):** RNA velocity inference using deterministic, stochastic, and dynamical models (Bergen et al., 2020).

- **[veloVI](https://docs.scvi-tools.org/en/1.3.3/tutorials/notebooks/scrna/velovi.html):** Practical tutorial on RNA velocity inference using variational inference (Gayoso et al., 2024). veloVI is implemented within the **[scvi-tools](https://docs.scvi-tools.org/)** ecosystem, a Python framework for probabilistic modeling and deep learning in single-cell omics.
