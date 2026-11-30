SOURCES := even-parity-dfa.tex binary-nfa.tex subset-dfa.tex course-trie.tex
OUTPUT_DIR := ../../images/G09
BUILD_DIR ?= /tmp/cosi29a-g09-page-diagrams
SVGS := $(SOURCES:%.tex=$(OUTPUT_DIR)/%.svg)

.PHONY: all clean
all: $(SVGS)

$(OUTPUT_DIR)/%.svg: %.tex
	mkdir -p $(BUILD_DIR) $(OUTPUT_DIR)
	pdflatex -interaction=nonstopmode -halt-on-error -output-directory=$(BUILD_DIR) $<
	pdftocairo -svg $(BUILD_DIR)/$*.pdf $@

clean:
	rm -f $(addprefix $(BUILD_DIR)/,$(SOURCES:%.tex=%.aux) $(SOURCES:%.tex=%.log) $(SOURCES:%.tex=%.pdf))
