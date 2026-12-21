FROM opensearchproject/opensearch:2.19.8

RUN /usr/share/opensearch/bin/opensearch-plugin install analysis-icu && \
    /usr/share/opensearch/bin/opensearch-plugin install analysis-kuromoji && \
    /usr/share/opensearch/bin/opensearch-plugin install analysis-smartcn && \
    /usr/share/opensearch/bin/opensearch-plugin install analysis-stempel
