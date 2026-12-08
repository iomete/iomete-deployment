# Usage: make VERSION=4.1.0 TARGET_REPO=registry.example.com/iomete [TOOL=crane] [COPY_FLAGS=...] [DRY_RUN=1]
VERSION ?=
TARGET_REPO ?=
TOOL ?= skopeo
COPY_FLAGS ?=

LIST := $(VERSION)/images.list
VERSIONS := $(patsubst %/images.list,%,$(wildcard */images.list))

COPY_skopeo = skopeo copy --all --preserve-digests $(COPY_FLAGS) docker://$$src docker://$$dst
COPY_crane = crane copy $(COPY_FLAGS) $$src $$dst
COPY = $(COPY_$(TOOL))

.PHONY: mirror
mirror:
	@test -n "$(VERSION)" -a -f "$(LIST)" || { echo "Set VERSION to one of: $(VERSIONS)"; exit 1; }
	@test -n "$(TARGET_REPO)" || { echo "Set TARGET_REPO, e.g. TARGET_REPO=registry.example.com/iomete"; exit 1; }
	@test -n "$(COPY)" || { echo "TOOL must be skopeo or crane"; exit 1; }
	@set -e; for img in $$(cat $(LIST)); do \
		ref=$${img%@*}; \
		case $$img in *@*) src=$${ref%:*}@$${img#*@} ;; *) src=$$img ;; esac; \
		dst=$(TARGET_REPO)/$${ref##*/}; \
		echo "$(COPY)"; \
		$(if $(DRY_RUN),,$(COPY);) \
	done
