upstream = ../operator
override KOPIUM := $(abspath ../tools/kopium/target/release/kopium)
include $(upstream)/Makefile

.PHONY: force-kopium
force-kopium:

$(KOPIUM): force-kopium
	cargo build --locked --release --bin kopium \
		--manifest-path ../tools/kopium/Cargo.toml \
		--target-dir $(abspath ../tools/kopium/target)

# to avoid interpretation as argument delimiter
comma := ,

$(CRD_RS_PATH)/%.rs: $(CRD_YAML_PATH)/*_%.yaml $(KOPIUM) $(CRD_RS_PATH)
	$(KOPIUM) -f $< --derive Default > $@
	sed -Ei 'N; s/, Default\)\]\n(pub struct (MachineConfigPoolStatusPoolSynchronizersStatus(PoolSynchronizerType)?|AzureMachineProviderSpec(DataDisks|DiagnosticsBoot|SecurityProfileSettings)))/)]\n\1/; P; D' $@
	rustfmt $@

trusted-cluster-gen-downstream: $(MAKEFILE_DIR)api/trusted-cluster-gen.go
	cd $(MAKEFILE_DIR) && go build $<

generate-downstream: $(CONTROLLER_GEN)
	$(call controller-gen,github.com/openshift/api/machineconfiguration/v1,*machineconfig{s$(comma)pools}*)
	$(call controller-gen,github.com/openshift/api/machine/v1beta1,*{machines$(comma)azure*specs}*)

crds-rs-downstream: generate-downstream $(KOPIUM) $(CRD_RS_PATH)
	# Ignore LOCALBIN's timestamp so upstream cannot replace the source-built kopium.
	cd $(MAKEFILE_DIR) && $(MAKE) -o $(LOCALBIN) \
		KOPIUM=$(KOPIUM) MAKE='$(MAKE) -o $(LOCALBIN)' generate-openshift crds-rs
	$(MAKE) $(shell find $(CRD_YAML_PATH) -maxdepth 1 -type f -name '*.yaml' \
		| sed -E 's|$(CRD_YAML_PATH)/.*_(.*)\.yaml|$(CRD_RS_PATH)/\1.rs|')

INTEGRATION_TEST_FLAGS = -- --nocapture --test-threads=$(INTEGRATION_TEST_THREADS)
scale-tests: crds-rs-downstream trusted-cluster-gen-downstream
	UPSTREAM_DIR=$$(realpath ../operator) PLATFORM=openshift $(INTEGRATION_TEST_ENV) \
	cargo test --test scale $(INTEGRATION_TEST_FLAGS)
