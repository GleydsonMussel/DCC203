MAIN = projeto
LATEX = pdflatex
BIBTEX = bibtex
OUTDIR = output

.PHONY: all clean

all: $(OUTDIR)
	$(LATEX) -interaction=nonstopmode -output-directory=$(OUTDIR) $(MAIN).tex
	-$(BIBTEX) $(OUTDIR)/$(MAIN)
	$(LATEX) -interaction=nonstopmode -output-directory=$(OUTDIR) $(MAIN).tex
	$(LATEX) -interaction=nonstopmode -output-directory=$(OUTDIR) $(MAIN).tex

$(OUTDIR):
	mkdir -p $(OUTDIR)

clean:
	rm -rf $(OUTDIR)
