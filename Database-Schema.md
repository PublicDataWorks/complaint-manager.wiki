```-- public.addresses definition

-- Drop table

-- DROP TABLE public.addresses;

CREATE TABLE public.addresses (
	id serial4 NOT NULL,
	street_address varchar(255) NULL,
	street_address2 varchar(25) NULL,
	city varchar(255) DEFAULT ''::character varying NULL,
	state varchar(255) DEFAULT ''::character varying NULL,
	zip_code varchar(255) DEFAULT ''::character varying NULL,
	country varchar(255) DEFAULT ''::character varying NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	"intersection" varchar(255) DEFAULT ''::character varying NULL,
	deleted_at timestamptz NULL,
	addressable_type public."enum_addresses_addressable_type" NULL,
	addressable_id int4 NULL,
	lat float8 NULL,
	lng float8 NULL,
	place_id varchar(1023) NULL,
	additional_location_info varchar(255) NULL,
	CONSTRAINT addresses_pkey PRIMARY KEY (id)
);


-- public.allegations definition

-- Drop table

-- DROP TABLE public.allegations;

CREATE TABLE public.allegations (
	id serial4 NOT NULL,
	"rule" varchar(255) NULL,
	paragraph varchar(255) NULL,
	directive varchar(255) NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	deleted_at timestamp NULL,
	CONSTRAINT allegations_pkey PRIMARY KEY (id)
);


-- public.audits definition

-- Drop table

-- DROP TABLE public.audits;

CREATE TABLE public.audits (
	id serial4 NOT NULL,
	reference_id int4 NULL,
	audit_action varchar(255) NOT NULL,
	"user" varchar(255) NOT NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	manager_type varchar(255) DEFAULT NULL::character varying NOT NULL,
	CONSTRAINT audits_pkey PRIMARY KEY (id)
);


-- public.case_classifications definition

-- Drop table

-- DROP TABLE public.case_classifications;

CREATE TABLE public.case_classifications (
	id serial4 NOT NULL,
	case_id int4 NOT NULL,
	classification_id int4 NOT NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	deleted_at timestamptz NULL,
	CONSTRAINT case_classifications_pkey PRIMARY KEY (id)
);


-- public.case_note_actions definition

-- Drop table

-- DROP TABLE public.case_note_actions;

CREATE TABLE public.case_note_actions (
	id serial4 NOT NULL,
	"name" varchar(255) NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	CONSTRAINT case_note_actions_pkey PRIMARY KEY (id)
);


-- public.case_statuses definition

-- Drop table

-- DROP TABLE public.case_statuses;

CREATE TABLE public.case_statuses (
	id serial4 NOT NULL,
	"name" varchar(50) NOT NULL,
	order_key int4 NOT NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	CONSTRAINT case_statuses_pkey PRIMARY KEY (id)
);


-- public.civilian_titles definition

-- Drop table

-- DROP TABLE public.civilian_titles;

CREATE TABLE public.civilian_titles (
	id serial4 NOT NULL,
	"name" varchar(255) NOT NULL,
	"createdAt" timestamptz NOT NULL,
	"updatedAt" timestamptz NOT NULL,
	CONSTRAINT civilian_titles_pkey PRIMARY KEY (id)
);


-- public.classifications definition

-- Drop table

-- DROP TABLE public.classifications;

CREATE TABLE public.classifications (
	id serial4 NOT NULL,
	"name" varchar(255) NOT NULL,
	message text NOT NULL,
	"createdAt" timestamptz NOT NULL,
	"updatedAt" timestamptz NOT NULL,
	CONSTRAINT new_classifications_pkey PRIMARY KEY (id)
);


-- public.complaint_types definition

-- Drop table

-- DROP TABLE public.complaint_types;

CREATE TABLE public.complaint_types (
	id serial4 NOT NULL,
	"name" text NOT NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	CONSTRAINT complaint_types_name_key UNIQUE (name),
	CONSTRAINT complaint_types_pkey PRIMARY KEY (id)
);


-- public.configs definition

-- Drop table

-- DROP TABLE public.configs;

CREATE TABLE public.configs (
	"name" varchar(50) NOT NULL,
	value varchar(100) NOT NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	CONSTRAINT configs_pkey PRIMARY KEY (name)
);


-- public.directives definition

-- Drop table

-- DROP TABLE public.directives;

CREATE TABLE public.directives (
	id serial4 NOT NULL,
	"name" text NOT NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	CONSTRAINT directives_pkey PRIMARY KEY (id)
);


-- public.districts definition

-- Drop table

-- DROP TABLE public.districts;

CREATE TABLE public.districts (
	id serial4 NOT NULL,
	"name" varchar(255) NOT NULL,
	"createdAt" timestamptz NOT NULL,
	"updatedAt" timestamptz NOT NULL,
	CONSTRAINT districts_pkey PRIMARY KEY (id)
);


-- public.facilities definition

-- Drop table

-- DROP TABLE public.facilities;

CREATE TABLE public.facilities (
	id serial4 NOT NULL,
	abbreviation varchar(50) NOT NULL,
	"name" varchar(150) NOT NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	address text NULL,
	CONSTRAINT facilities_pkey PRIMARY KEY (id)
);


-- public.feature_toggles definition

-- Drop table

-- DROP TABLE public.feature_toggles;

CREATE TABLE public.feature_toggles (
	"name" varchar(100) NOT NULL,
	description varchar(100) NOT NULL,
	enabled bool NOT NULL,
	is_dev bool NOT NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	CONSTRAINT feature_toggles_pkey PRIMARY KEY (name)
);


-- public.gender_identities definition

-- Drop table

-- DROP TABLE public.gender_identities;

CREATE TABLE public.gender_identities (
	id serial4 NOT NULL,
	"name" varchar(255) NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	CONSTRAINT gender_identities_pkey PRIMARY KEY (id)
);


-- public.how_did_you_hear_about_us_sources definition

-- Drop table

-- DROP TABLE public.how_did_you_hear_about_us_sources;

CREATE TABLE public.how_did_you_hear_about_us_sources (
	id serial4 NOT NULL,
	"name" varchar(255) NULL,
	"createdAt" timestamptz NOT NULL,
	"updatedAt" timestamptz NOT NULL,
	CONSTRAINT how_did_you_hear_about_us_sources_pkey PRIMARY KEY (id)
);


-- public.intake_sources definition

-- Drop table

-- DROP TABLE public.intake_sources;

CREATE TABLE public.intake_sources (
	id serial4 NOT NULL,
	"name" varchar(255) NULL,
	"createdAt" timestamptz NOT NULL,
	"updatedAt" timestamptz NOT NULL,
	CONSTRAINT intake_sources_pkey PRIMARY KEY (id)
);


-- public.legacy_data_change_audits definition

-- Drop table

-- DROP TABLE public.legacy_data_change_audits;

CREATE TABLE public.legacy_data_change_audits (
	id int4 DEFAULT nextval('data_change_audits_id_seq'::regclass) NOT NULL,
	case_id int4 NULL,
	model_name varchar(255) NOT NULL,
	model_id int4 NOT NULL,
	"snapshot" jsonb NOT NULL,
	"action" varchar(255) NOT NULL,
	changes jsonb NOT NULL,
	"user" varchar(255) NOT NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	model_description jsonb NULL,
	CONSTRAINT data_change_audits_pkey PRIMARY KEY (id)
);


-- public.letter_images definition

-- Drop table

-- DROP TABLE public.letter_images;

CREATE TABLE public.letter_images (
	id serial4 NOT NULL,
	image varchar(100) NOT NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	CONSTRAINT letter_images_pkey PRIMARY KEY (id)
);


-- public.letter_input_pages definition

-- Drop table

-- DROP TABLE public.letter_input_pages;

CREATE TABLE public.letter_input_pages (
	id serial4 NOT NULL,
	"name" varchar(100) NOT NULL,
	"key" varchar(100) NOT NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	CONSTRAINT letter_input_pages_pkey PRIMARY KEY (id)
);


-- public.letter_settings definition

-- Drop table

-- DROP TABLE public.letter_settings;

CREATE TABLE public.letter_settings (
	"type" varchar(50) NOT NULL,
	format varchar(50) DEFAULT 'Letter'::character varying NOT NULL,
	width varchar(50) DEFAULT '8.5in'::character varying NOT NULL,
	height varchar(50) DEFAULT '11in'::character varying NOT NULL,
	border varchar(50) DEFAULT '0.5in'::character varying NOT NULL,
	header_height varchar(50) DEFAULT '2in'::character varying NOT NULL,
	footer_height varchar(50) DEFAULT '0.7in'::character varying NOT NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	CONSTRAINT letter_settings_pkey PRIMARY KEY (type)
);


-- public.notifications definition

-- Drop table

-- DROP TABLE public.notifications;

CREATE TABLE public.notifications (
	id serial4 NOT NULL,
	case_note_id int4 NOT NULL,
	"user" varchar(255) NOT NULL,
	has_been_read bool NOT NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	deleted_at timestamptz NULL,
	CONSTRAINT notifications_pkey PRIMARY KEY (id)
);


-- public.officer_history_options definition

-- Drop table

-- DROP TABLE public.officer_history_options;

CREATE TABLE public.officer_history_options (
	id serial4 NOT NULL,
	"name" varchar(255) NULL,
	"createdAt" timestamptz NOT NULL,
	"updatedAt" timestamptz NOT NULL,
	CONSTRAINT officer_history_options_pkey PRIMARY KEY (id)
);


-- public.person_types definition

-- Drop table

-- DROP TABLE public.person_types;

CREATE TABLE public.person_types (
	"key" varchar(50) NOT NULL,
	description text NOT NULL,
	employee_description text NULL,
	abbreviation varchar(10) NOT NULL,
	legend text NOT NULL,
	dialog_action varchar(50) NOT NULL,
	is_default bool DEFAULT false NULL,
	sub_types _text NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	CONSTRAINT person_types_description_key UNIQUE (description),
	CONSTRAINT person_types_pkey PRIMARY KEY (key)
);


-- public.priority_levels definition

-- Drop table

-- DROP TABLE public.priority_levels;

CREATE TABLE public.priority_levels (
	id serial4 NOT NULL,
	"name" varchar(100) NOT NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	CONSTRAINT priority_levels_pkey PRIMARY KEY (id)
);


-- public.priority_reasons definition

-- Drop table

-- DROP TABLE public.priority_reasons;

CREATE TABLE public.priority_reasons (
	id serial4 NOT NULL,
	"name" varchar(100) NOT NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	CONSTRAINT priority_reasons_pkey PRIMARY KEY (id)
);


-- public.public_data_visualizations definition

-- Drop table

-- DROP TABLE public.public_data_visualizations;

CREATE TABLE public.public_data_visualizations (
	id serial4 NOT NULL,
	title varchar(100) NOT NULL,
	subtitle varchar(100) NOT NULL,
	query_type public."enum_visualization_query_type" NOT NULL,
	collapsed_text text NOT NULL,
	full_message text NULL,
	order_key int4 NOT NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	CONSTRAINT public_data_visualizations_order_key_key UNIQUE (order_key),
	CONSTRAINT public_data_visualizations_pkey PRIMARY KEY (id)
);


-- public.race_ethnicities definition

-- Drop table

-- DROP TABLE public.race_ethnicities;

CREATE TABLE public.race_ethnicities (
	id serial4 NOT NULL,
	"name" varchar(255) NULL,
	"createdAt" timestamptz NOT NULL,
	"updatedAt" timestamptz NOT NULL,
	CONSTRAINT race_ethnicities_pkey PRIMARY KEY (id)
);


-- public.recommended_actions definition

-- Drop table

-- DROP TABLE public.recommended_actions;

CREATE TABLE public.recommended_actions (
	id serial4 NOT NULL,
	description varchar(255) NOT NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	CONSTRAINT recommended_actions_pkey PRIMARY KEY (id)
);


-- public.rule_chapters definition

-- Drop table

-- DROP TABLE public.rule_chapters;

CREATE TABLE public.rule_chapters (
	id serial4 NOT NULL,
	"name" text NOT NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	CONSTRAINT rule_chapters_pkey PRIMARY KEY (id)
);


-- public.sequelize_data definition

-- Drop table

-- DROP TABLE public.sequelize_data;

CREATE TABLE public.sequelize_data (
	"name" varchar(255) NOT NULL,
	CONSTRAINT sequelize_data_pkey PRIMARY KEY (name)
);


-- public.sequelize_meta definition

-- Drop table

-- DROP TABLE public.sequelize_meta;

CREATE TABLE public.sequelize_meta (
	"name" varchar(255) NOT NULL,
	CONSTRAINT sequelize_meta_pkey PRIMARY KEY (name)
);


-- public.signers definition

-- Drop table

-- DROP TABLE public.signers;

CREATE TABLE public.signers (
	id serial4 NOT NULL,
	"name" varchar(100) NOT NULL,
	signature_file varchar(50) NOT NULL,
	nickname varchar(75) NOT NULL,
	title varchar(100) NULL,
	phone bpchar(12) NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	CONSTRAINT signers_pkey PRIMARY KEY (id)
);


-- public.tags definition

-- Drop table

-- DROP TABLE public.tags;

CREATE TABLE public.tags (
	id serial4 NOT NULL,
	"name" varchar(255) COLLATE "C" NOT NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	CONSTRAINT tags_pkey PRIMARY KEY (id)
);


-- public.cases_inmates definition

-- Drop table

-- DROP TABLE public.cases_inmates;

CREATE TABLE public.cases_inmates (
	case_id int4 NULL,
	inmate_id varchar(10) NULL,
	role_on_case public."enum_cases_officers_role_on_case" NULL,
	is_anonymous bool DEFAULT false NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	id serial4 NOT NULL,
	deleted_at timestamp NULL,
	notes text NULL,
	first_name varchar(75) NULL,
	middle_initial varchar(5) NULL,
	last_name varchar(75) NULL,
	suffix varchar(20) NULL,
	not_found_inmate_id varchar(75) NULL,
	facility varchar(75) NULL,
	person_type_key varchar(50) NULL,
	CONSTRAINT cases_inmates_pkey PRIMARY KEY (id),
	CONSTRAINT cases_inmates_person_types_fk FOREIGN KEY (person_type_key) REFERENCES public.person_types("key")
);


-- public.data_access_audits definition

-- Drop table

-- DROP TABLE public.data_access_audits;

CREATE TABLE public.data_access_audits (
	id serial4 NOT NULL,
	audit_id int4 NOT NULL,
	audit_subject varchar(255) NOT NULL,
	CONSTRAINT data_access_audits_pkey PRIMARY KEY (id),
	CONSTRAINT data_access_audits_audit_id_fkey FOREIGN KEY (audit_id) REFERENCES public.audits(id)
);


-- public.data_access_values definition

-- Drop table

-- DROP TABLE public.data_access_values;

CREATE TABLE public.data_access_values (
	id serial4 NOT NULL,
	data_access_audit_id int4 NOT NULL,
	association varchar(255) NOT NULL,
	fields jsonb NOT NULL,
	CONSTRAINT data_access_values_pkey PRIMARY KEY (id),
	CONSTRAINT data_access_values_data_access_audit_id_fkey FOREIGN KEY (data_access_audit_id) REFERENCES public.data_access_audits(id)
);


-- public.data_change_audits definition

-- Drop table

-- DROP TABLE public.data_change_audits;

CREATE TABLE public.data_change_audits (
	id serial4 NOT NULL,
	audit_id int4 NOT NULL,
	model_name varchar(255) NOT NULL,
	model_description jsonb NULL,
	model_id int4 NOT NULL,
	"snapshot" jsonb NOT NULL,
	changes jsonb NOT NULL,
	CONSTRAINT data_change_audits_pkey1 PRIMARY KEY (id),
	CONSTRAINT data_change_audits_audit_id_fkey FOREIGN KEY (audit_id) REFERENCES public.audits(id)
);


-- public.export_audits definition

-- Drop table

-- DROP TABLE public.export_audits;

CREATE TABLE public.export_audits (
	id serial4 NOT NULL,
	audit_id int4 NOT NULL,
	export_type varchar(255) NOT NULL,
	range_type varchar(255) NULL,
	range_start varchar(255) NULL,
	range_end varchar(255) NULL,
	CONSTRAINT export_audits_pkey PRIMARY KEY (id),
	CONSTRAINT export_audits_audit_id_fkey FOREIGN KEY (audit_id) REFERENCES public.audits(id)
);


-- public.file_audits definition

-- Drop table

-- DROP TABLE public.file_audits;

CREATE TABLE public.file_audits (
	id serial4 NOT NULL,
	audit_id int4 NOT NULL,
	file_type varchar(255) NOT NULL,
	file_name varchar(255) NULL,
	CONSTRAINT file_audits_pkey PRIMARY KEY (id),
	CONSTRAINT file_audits_audit_id_fkey FOREIGN KEY (audit_id) REFERENCES public.audits(id)
);


-- public.housing_units definition

-- Drop table

-- DROP TABLE public.housing_units;

CREATE TABLE public.housing_units (
	id serial4 NOT NULL,
	"name" varchar(50) NOT NULL,
	facility_id int4 NOT NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	CONSTRAINT housing_units_pkey PRIMARY KEY (id),
	CONSTRAINT fk_facility_id FOREIGN KEY (facility_id) REFERENCES public.facilities(id)
);


-- public.inmates definition

-- Drop table

-- DROP TABLE public.inmates;

CREATE TABLE public.inmates (
	inmate_id varchar(10) NOT NULL,
	first_name varchar(100) NOT NULL,
	last_name varchar(100) NOT NULL,
	region varchar(20) NULL,
	facility varchar(50) NULL,
	location_sub_1 varchar(50) NULL,
	location_sub_2 varchar(50) NULL,
	location_sub_3 varchar(50) NULL,
	location_sub_4 varchar(50) NULL,
	housing varchar(50) NULL,
	current_location varchar(50) NULL,
	status varchar(50) NULL,
	custody_status varchar(50) NULL,
	custody_status_reason text NULL,
	security_classification varchar(20) NULL,
	gender varchar(10) NULL,
	primary_ethnicity varchar(100) NULL,
	race varchar(100) NULL,
	muster varchar(50) NULL,
	indigent bool NULL,
	release_type varchar(100) NULL,
	classification_date date NULL,
	booking_start_date date NULL,
	tentative_release_date date NULL,
	booking_end_date date NULL,
	actual_release_date date NULL,
	weekender bool NULL,
	date_of_birth date NULL,
	age int4 NULL,
	country_of_birth varchar(100) NULL,
	citizenship varchar(100) NULL,
	religion varchar(50) NULL,
	"language" varchar(50) NULL,
	date_death_recorded date NULL,
	sentence_length varchar(80) NULL,
	on_count bool NULL,
	transfer_date date NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	facility_id int4 NULL,
	address varchar(255) NULL,
	deleted_at timestamp NULL,
	CONSTRAINT inmates_pkey PRIMARY KEY (inmate_id),
	CONSTRAINT facility_id_fkey FOREIGN KEY (facility_id) REFERENCES public.facilities(id)
);


-- public.legacy_data_access_audits definition

-- Drop table

-- DROP TABLE public.legacy_data_access_audits;

CREATE TABLE public.legacy_data_access_audits (
	id serial4 NOT NULL,
	audit_id int4 NOT NULL,
	audit_subject varchar(255) NOT NULL,
	audit_details jsonb NOT NULL,
	CONSTRAINT legacy_data_access_audits_pkey PRIMARY KEY (id),
	CONSTRAINT legacy_data_access_audits_audit_id_fkey FOREIGN KEY (audit_id) REFERENCES public.audits(id)
);


-- public.letter_types definition

-- Drop table

-- DROP TABLE public.letter_types;

CREATE TABLE public.letter_types (
	id serial4 NOT NULL,
	"type" varchar(100) NOT NULL,
	default_sender int4 NOT NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	"template" text DEFAULT ''::text NOT NULL,
	editable_template text NULL,
	required_status int4 NULL,
	requires_approval bool NULL,
	has_edit_page bool NULL,
	default_recipient text NULL,
	default_recipient_address text NULL,
	CONSTRAINT letter_types_pkey PRIMARY KEY (id),
	CONSTRAINT letter_types_type_key UNIQUE (type),
	CONSTRAINT case_statuses_fk FOREIGN KEY (required_status) REFERENCES public.case_statuses(id),
	CONSTRAINT letter_types_default_sender_fkey FOREIGN KEY (default_sender) REFERENCES public.signers(id)
);


-- public.letter_types_letter_images definition

-- Drop table

-- DROP TABLE public.letter_types_letter_images;

CREATE TABLE public.letter_types_letter_images (
	id serial4 NOT NULL,
	image_id int4 NOT NULL,
	letter_id int4 NOT NULL,
	max_width varchar(100) NULL,
	"name" varchar(100) NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	CONSTRAINT letter_types_letter_images_pkey PRIMARY KEY (id),
	CONSTRAINT letter_types_letter_images_image_id_fkey FOREIGN KEY (image_id) REFERENCES public.letter_images(id),
	CONSTRAINT letter_types_letter_images_letter_id_fkey FOREIGN KEY (letter_id) REFERENCES public.letter_types(id)
);


-- public.officers definition

-- Drop table

-- DROP TABLE public.officers;

CREATE TABLE public.officers (
	id serial4 NOT NULL,
	first_name varchar(255) NULL,
	middle_name varchar(255) NULL,
	last_name varchar(255) NULL,
	"rank" varchar(255) NULL,
	race varchar(255) NULL,
	sex varchar(255) NULL,
	dob date NULL,
	bureau varchar(255) NULL,
	district varchar(255) NULL,
	work_status varchar(255) NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	supervisor_employee_id int4 NULL,
	hire_date date NULL,
	end_date date NULL,
	employee_type public."enum_officers_employee_type" NULL,
	employee_id int4 NOT NULL,
	district_id int4 NULL,
	CONSTRAINT officers_employee_id_key UNIQUE (employee_id),
	CONSTRAINT officers_pkey PRIMARY KEY (id),
	CONSTRAINT officers_district_id_fkey FOREIGN KEY (district_id) REFERENCES public.districts(id)
);


-- public.cases definition

-- Drop table

-- DROP TABLE public.cases;

CREATE TABLE public.cases (
	id serial4 NOT NULL,
	first_contact_date date DEFAULT '2018-07-31'::date NOT NULL,
	narrative_details text NULL,
	created_by varchar(255) NOT NULL,
	assigned_to varchar(255) NOT NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	narrative_summary varchar(500) NULL,
	incident_date date NULL,
	incident_time time NULL,
	complaint_type text DEFAULT 'Civilian Initiated'::text NOT NULL,
	intake_source_id int4 NULL,
	deleted_at timestamptz NULL,
	"year" int4 NOT NULL,
	case_number int4 NOT NULL,
	pib_case_number varchar(25) NULL,
	how_did_you_hear_about_us_source_id int4 NULL,
	district_id int4 NULL,
	incident_timezone bpchar(3) NULL,
	status int4 NULL,
	complaint_type_id int4 NULL,
	is_case bool DEFAULT true NULL,
	priority_level_id int4 NULL,
	priority_reason_id int4 NULL,
	facility_id int4 NULL,
	housing_unit_id int4 NULL,
	CONSTRAINT cases_pkey PRIMARY KEY (id),
	CONSTRAINT cases_unique_reference_number UNIQUE (year, case_number),
	CONSTRAINT case_housing_unit_id_fk FOREIGN KEY (housing_unit_id) REFERENCES public.housing_units(id),
	CONSTRAINT case_priority_level_id_fk FOREIGN KEY (priority_level_id) REFERENCES public.priority_levels(id),
	CONSTRAINT case_priority_reason_id_fk FOREIGN KEY (priority_reason_id) REFERENCES public.priority_reasons(id),
	CONSTRAINT case_statuses_fk FOREIGN KEY (status) REFERENCES public.case_statuses(id),
	CONSTRAINT cases_complaint_types_fk FOREIGN KEY (complaint_type_id) REFERENCES public.complaint_types(id),
	CONSTRAINT cases_district_id_fkey FOREIGN KEY (district_id) REFERENCES public.districts(id),
	CONSTRAINT cases_how_did_you_hear_about_us_source_id_fkey FOREIGN KEY (how_did_you_hear_about_us_source_id) REFERENCES public.how_did_you_hear_about_us_sources(id),
	CONSTRAINT cases_intake_source_id_fkey FOREIGN KEY (intake_source_id) REFERENCES public.intake_sources(id),
	CONSTRAINT facility_id_fk FOREIGN KEY (facility_id) REFERENCES public.facilities(id)
);


-- public.cases_officers definition

-- Drop table

-- DROP TABLE public.cases_officers;

CREATE TABLE public.cases_officers (
	id serial4 NOT NULL,
	case_id int4 NOT NULL,
	officer_id int4 NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	notes text NULL,
	role_on_case public."enum_cases_officers_role_on_case" NULL,
	first_name varchar(255) NULL,
	middle_name varchar(255) NULL,
	last_name varchar(255) NULL,
	employee_id int4 NULL,
	supervisor_employee_id int4 NULL,
	supervisor_first_name varchar(255) NULL,
	supervisor_middle_name varchar(255) NULL,
	supervisor_last_name varchar(255) NULL,
	employee_type public."enum_cases_officers_employee_type" NULL,
	district varchar(255) NULL,
	bureau varchar(255) NULL,
	"rank" varchar(255) NULL,
	dob date NULL,
	end_date date NULL,
	hire_date date NULL,
	sex varchar(255) NULL,
	race varchar(255) NULL,
	work_status varchar(255) NULL,
	deleted_at timestamptz NULL,
	is_anonymous bool DEFAULT false NULL,
	case_employee_type varchar(255) DEFAULT 'Officer'::character varying NOT NULL,
	phone_number varchar(10) NULL,
	email varchar(100) NULL,
	person_type varchar(50) NULL,
	CONSTRAINT cases_officers_pkey PRIMARY KEY (id),
	CONSTRAINT "unique-case-officer-pair" UNIQUE (case_id, officer_id, deleted_at),
	CONSTRAINT cases_officers_case_id_fkey FOREIGN KEY (case_id) REFERENCES public.cases(id),
	CONSTRAINT cases_officers_officer_id_fkey FOREIGN KEY (officer_id) REFERENCES public.officers(id),
	CONSTRAINT cases_officers_person_types_fk FOREIGN KEY (person_type) REFERENCES public.person_types("key")
);


-- public.civilians definition

-- Drop table

-- DROP TABLE public.civilians;

CREATE TABLE public.civilians (
	id serial4 NOT NULL,
	case_id int4 NULL,
	first_name varchar(25) NULL,
	middle_initial varchar(1) NULL,
	last_name varchar(25) NULL,
	suffix varchar(25) NULL,
	birth_date date NULL,
	role_on_case public."enum_civilians_role_on_case" NULL,
	gender_identity public."enum_civilians_gender_identity" NULL,
	race_ethnicity varchar(255) NULL,
	phone_number varchar(10) NULL,
	email varchar(100) NULL,
	additional_info text NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	deleted_at timestamptz NULL,
	title varchar(5) NULL,
	race_ethnicity_id int4 NULL,
	is_anonymous bool DEFAULT false NULL,
	gender_identity_id int4 NULL,
	civilian_title_id int4 NULL,
	person_type varchar(255) NULL,
	person_subtype varchar(255) NULL,
	CONSTRAINT civilians_pkey PRIMARY KEY (id),
	CONSTRAINT civilians_case_id_fkey FOREIGN KEY (case_id) REFERENCES public.cases(id),
	CONSTRAINT civilians_civilian_title_id_fkey FOREIGN KEY (civilian_title_id) REFERENCES public.civilian_titles(id),
	CONSTRAINT civilians_gender_identity_id_fkey FOREIGN KEY (gender_identity_id) REFERENCES public.gender_identities(id),
	CONSTRAINT civilians_race_ethnicity_id_fkey FOREIGN KEY (race_ethnicity_id) REFERENCES public.race_ethnicities(id),
	CONSTRAINT person_types_fk FOREIGN KEY (person_type) REFERENCES public.person_types("key")
);


-- public.complainant_letters definition

-- Drop table

-- DROP TABLE public.complainant_letters;

CREATE TABLE public.complainant_letters (
	id serial4 NOT NULL,
	case_id int4 NOT NULL,
	final_pdf_filename varchar(255) NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	complainant_civilian_id int4 NULL,
	complainant_officer_id int4 NULL,
	CONSTRAINT complainant_letters_pkey PRIMARY KEY (id),
	CONSTRAINT complainant_letters_case_id_fkey FOREIGN KEY (case_id) REFERENCES public.cases(id),
	CONSTRAINT complainant_letters_complainant_civilian_id_fkey FOREIGN KEY (complainant_civilian_id) REFERENCES public.civilians(id),
	CONSTRAINT complainant_letters_complainant_officer_id_fkey FOREIGN KEY (complainant_officer_id) REFERENCES public.cases_officers(id)
);


-- public.letter_officers definition

-- Drop table

-- DROP TABLE public.letter_officers;

CREATE TABLE public.letter_officers (
	id serial4 NOT NULL,
	case_officer_id int4 NOT NULL,
	num_historical_high_allegations int4 NULL,
	num_historical_med_allegations int4 NULL,
	num_historical_low_allegations int4 NULL,
	historical_behavior_notes text NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	deleted_at timestamptz NULL,
	recommended_action_notes text NULL,
	officer_history_option_id int4 NULL,
	CONSTRAINT referral_letter_officers_pkey PRIMARY KEY (id),
	CONSTRAINT letter_officers_officer_history_option_id_fkey FOREIGN KEY (officer_history_option_id) REFERENCES public.officer_history_options(id),
	CONSTRAINT referral_letter_officers_case_officer_id_fkey FOREIGN KEY (case_officer_id) REFERENCES public.cases_officers(id)
);


-- public.letter_type_complaint_type definition

-- Drop table

-- DROP TABLE public.letter_type_complaint_type;

CREATE TABLE public.letter_type_complaint_type (
	id serial4 NOT NULL,
	letter_type_id int4 NOT NULL,
	complaint_type_id int4 NOT NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	CONSTRAINT letter_type_complaint_type_pkey PRIMARY KEY (id),
	CONSTRAINT letter_type_complaint_type_complaint_type_id_fkey FOREIGN KEY (complaint_type_id) REFERENCES public.complaint_types(id),
	CONSTRAINT letter_type_complaint_type_letter_type_id_fkey FOREIGN KEY (letter_type_id) REFERENCES public.letter_types(id)
);


-- public.letter_type_letter_input_pages definition

-- Drop table

-- DROP TABLE public.letter_type_letter_input_pages;

CREATE TABLE public.letter_type_letter_input_pages (
	id serial4 NOT NULL,
	letter_input_pages_id int4 NULL,
	letter_types_id int4 NULL,
	CONSTRAINT letter_type_letter_input_pages_pkey PRIMARY KEY (id),
	CONSTRAINT letter_type_letter_input_pages_letter_input_pages_id_fkey FOREIGN KEY (letter_input_pages_id) REFERENCES public.letter_input_pages(id),
	CONSTRAINT letter_type_letter_input_pages_letter_types_id_fkey FOREIGN KEY (letter_types_id) REFERENCES public.letter_types(id)
);


-- public.letters definition

-- Drop table

-- DROP TABLE public.letters;

CREATE TABLE public.letters (
	id serial4 NOT NULL,
	case_id int4 NULL,
	recipient text NULL,
	recipient_address text NULL,
	sender text NULL,
	transcribed_by varchar(255) NULL,
	edited_letter_html text NULL,
	final_pdf_filename varchar(255) NULL,
	created_at timestamptz NULL,
	updated_at timestamptz NULL,
	type_id int4 NULL,
	CONSTRAINT letters_pkey PRIMARY KEY (id),
	CONSTRAINT letter_types_fk FOREIGN KEY (type_id) REFERENCES public.letter_types(id),
	CONSTRAINT letters_case_id_fkey FOREIGN KEY (case_id) REFERENCES public.cases(id)
);


-- public.officers_allegations definition

-- Drop table

-- DROP TABLE public.officers_allegations;

CREATE TABLE public.officers_allegations (
	id serial4 NOT NULL,
	details text NOT NULL,
	case_officer_id int4 NOT NULL,
	allegation_id int4 NOT NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	deleted_at timestamptz NULL,
	severity public."enum_officers_allegations_severity" NOT NULL,
	chapter int4 NULL,
	directive int4 NULL,
	custom_directive text NULL,
	CONSTRAINT officers_allegations_pkey PRIMARY KEY (id),
	CONSTRAINT officers_allegations_allegation_id_fkey FOREIGN KEY (allegation_id) REFERENCES public.allegations(id),
	CONSTRAINT officers_allegations_case_officer_id_fkey FOREIGN KEY (case_officer_id) REFERENCES public.cases_officers(id),
	CONSTRAINT officers_allegations_chapters_fk FOREIGN KEY (chapter) REFERENCES public.rule_chapters(id),
	CONSTRAINT officers_allegations_directives_fk FOREIGN KEY (directive) REFERENCES public.directives(id)
);


-- public.referral_letter_officer_history_notes definition

-- Drop table

-- DROP TABLE public.referral_letter_officer_history_notes;

CREATE TABLE public.referral_letter_officer_history_notes (
	id serial4 NOT NULL,
	referral_letter_officer_id int4 NOT NULL,
	pib_case_number varchar(255) NULL,
	details text NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	deleted_at timestamptz NULL,
	CONSTRAINT referral_letter_officer_history_notes_pkey PRIMARY KEY (id),
	CONSTRAINT referral_letter_officer_history_referral_letter_officer_id_fkey FOREIGN KEY (referral_letter_officer_id) REFERENCES public.letter_officers(id)
);


-- public.referral_letter_officer_recommended_actions definition

-- Drop table

-- DROP TABLE public.referral_letter_officer_recommended_actions;

CREATE TABLE public.referral_letter_officer_recommended_actions (
	id serial4 NOT NULL,
	referral_letter_officer_id int4 NOT NULL,
	recommended_action_id int4 NOT NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	deleted_at timestamptz NULL,
	CONSTRAINT referral_letter_officer_recommended_actions_pkey PRIMARY KEY (id),
	CONSTRAINT referral_letter_officer_recommended_actions_unique UNIQUE (referral_letter_officer_id, recommended_action_id, deleted_at),
	CONSTRAINT referral_letter_officer_recommended_actions_recommended_action_ FOREIGN KEY (recommended_action_id) REFERENCES public.recommended_actions(id),
	CONSTRAINT referral_letter_officer_recommended_actions_referral_letter_off FOREIGN KEY (referral_letter_officer_id) REFERENCES public.letter_officers(id)
);


-- public.referral_letters definition

-- Drop table

-- DROP TABLE public.referral_letters;

CREATE TABLE public.referral_letters (
	id serial4 NOT NULL,
	case_id int4 NOT NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	include_retaliation_concerns bool NULL,
	recipient text NULL,
	sender text NULL,
	transcribed_by varchar(255) NULL,
	edited_letter_html text NULL,
	final_pdf_filename varchar(255) NULL,
	recipient_address text NULL,
	CONSTRAINT referral_letters_pkey PRIMARY KEY (id),
	CONSTRAINT referral_letters_case_id_fkey FOREIGN KEY (case_id) REFERENCES public.cases(id)
);


-- public.action_audits definition

-- Drop table

-- DROP TABLE public.action_audits;

CREATE TABLE public.action_audits (
	id int4 DEFAULT nextval('audit_logs_id_seq'::regclass) NOT NULL,
	"action" varchar(255) NOT NULL,
	"user" varchar(255) NOT NULL,
	case_id int4 NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	audit_type varchar(255) NOT NULL,
	subject varchar(255) NULL,
	audit_details jsonb NULL,
	CONSTRAINT audit_logs_pkey PRIMARY KEY (id),
	CONSTRAINT audit_logs_case_id_fkey FOREIGN KEY (case_id) REFERENCES public.cases(id)
);


-- public.attachments definition

-- Drop table

-- DROP TABLE public.attachments;

CREATE TABLE public.attachments (
	id serial4 NOT NULL,
	case_id int4 NOT NULL,
	file_name varchar(255) NOT NULL,
	description varchar(200) NOT NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	CONSTRAINT attachments_pkey PRIMARY KEY (id),
	CONSTRAINT attachments_case_id_fkey FOREIGN KEY (case_id) REFERENCES public.cases(id)
);


-- public.case_notes definition

-- Drop table

-- DROP TABLE public.case_notes;

CREATE TABLE public.case_notes (
	id int4 DEFAULT nextval('user_actions_id_seq'::regclass) NOT NULL,
	case_id int4 NOT NULL,
	"user" varchar(255) NOT NULL,
	action_taken_at timestamptz NOT NULL,
	notes text NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	deleted_at timestamptz NULL,
	case_note_action_id int4 NULL,
	CONSTRAINT user_actions_pkey PRIMARY KEY (id),
	CONSTRAINT case_notes_case_note_action_id_fkey FOREIGN KEY (case_note_action_id) REFERENCES public.case_note_actions(id),
	CONSTRAINT user_actions_case_id_fkey FOREIGN KEY (case_id) REFERENCES public.cases(id)
);


-- public.case_tags definition

-- Drop table

-- DROP TABLE public.case_tags;

CREATE TABLE public.case_tags (
	id serial4 NOT NULL,
	created_at timestamptz NOT NULL,
	updated_at timestamptz NOT NULL,
	case_id int4 NOT NULL,
	tag_id int4 NOT NULL,
	CONSTRAINT case_tags_pkey PRIMARY KEY (id),
	CONSTRAINT case_tags_case_id_fkey FOREIGN KEY (case_id) REFERENCES public.cases(id),
	CONSTRAINT case_tags_tag_id_fkey FOREIGN KEY (tag_id) REFERENCES public.tags(id)
);```