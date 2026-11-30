SOURCES := digraph.tex digraph-classes.tex quotient-dag.tex
OUTPUT_DIR := ../../images/G08
BUILD_DIR ?= /tmp/cosi29a-g08-page-diagrams
SVGS := $(SOURCES:%.tex=$(OUTPUT_DIR)/%.svg)

.PHONY: all clean
all: $(SVGS)

$(OUTPUT_DIR)/%.svg: %.tex
	mkdir -p $(BUILD_DIR) $(OUTPUT_DIR)
	pdflatex -interaction=nonstopmode -halt-on-error -output-directory=$(BUILD_DIR) $<
	pdftocairo -svg $(BUILD_DIR)/$*.pdf $@

clean:
	rm -f $(addprefix $(BUILD_DIR)/,$(SOURCES:%.tex=%.aux) $(SOURCES:%.tex=%.log) $(SOURCES:%.tex=%.pdf))
