SRCS = $(wildcard *.txt)
PNGS = $(SRCS:.txt=.png)

ASCEE = ~/projects/ascee/ascee

all: $(PNGS)

%.png: %.txt
	$(ASCEE) -f png $<

info:
	@echo $(PNGS)
