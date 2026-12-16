# What the judge said: 20261215T160941Z_gpt-5.4_pilot2c

Judge: openai gpt-5.4, effort high, prompts v3. The judge was checked with planted errors only, not against a scientist. The judge is the model that wrote this hypothesis, so it may be lenient with its own writing.

Each passage is quoted in its own words and marked with what the judge says it does: *states* the assertion, states the *reverse*, or is *weaker*.

## Version 0

- CAI-support: 0.41 (9 of 22): 7 supported, 2 combined, 0 opposite, 11 partly, 2 not found
- ICR: 0.12 (1 of 8)
- Novelty: 0.25 (2 of 8)

### Flagged: a passage states the opposite, or none states it: 2

- **claim_0** (claim), `not_found`: The reason that transition-graph entropy of HMM-derived brain states during naturalistic viewing is a stronger predictor of dimensional trait variation than fractional occupancy of any single state is theoretical.
  - No cited passage bears on it.
- **claim_0** (claim), `not_found`: Flexibility is by construction a property of how the brain moves between configurations, not which configuration it visits most.
  - No cited passage bears on it.

### Combined: no single passage states it, several together do: 2

- **claim_1** (claim), `combined`: Metastate-transition profiles are subject-specific.
  - *Why together:* P34 says transition probabilities can vary across subjects, and P12 specifies that the differing probabilities include transitions between metastates 2 and 1, together supporting subject-specific metastate-transition profiles. (joins transition_probabilities_vary_across_subjects, metastate_1_high_occupancy_group_has_larger_2_to_1_transitions)
  - weaker: "relating its cross-subject variability to behavior and heritability." (vidaurre-smith-woolrich-2017-pnas.pdf, `cross_subject_variability_related_to_heritability`)
  - weaker: "identical twins, followed by nonidentical twins and then nontwin siblings, all have a closer metastate profile than unrelated individuals." (vidaurre-smith-woolrich-2017-pnas.pdf, `familial_gradient_metastate_profile_similarity`)
  - weaker: "much larger transition probabilities from metastate 2 to metastate 1 in the first group, and the opposite in the second group." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_1_high_occupancy_group_has_larger_2_to_1_transitions`)
  - weaker: "predict the metastate occupancy in a new session using the occupancy from previous sessions" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_occupancy_predicted_by_behavior`)
  - weaker: "the proportion of time spent in each metastate is very subject-specific and significantly heritable." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_occupancy_subject_specific`)
  - weaker: "the time spent in each metastate is subject-specific, is heritable, and relates to behavior." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_time_subject_specific_heritable_behavior`)
  - weaker: "suggesting that the metastates are not only subject-specific but also relevant to behavior." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastates_subject_specific_and_behavior_relevant`)
  - weaker: "each subject has a characteristic state time course" (vidaurre-smith-woolrich-2017-pnas.pdf, `subject_characteristic_state_time_course`)
  - weaker: "the proportion of time that a subject spends in each brain network and metastate is a consistent subject-specific measure" (vidaurre-smith-woolrich-2017-pnas.pdf, `time_in_network_and_metastate_subject_specific`)
  - weaker: "Time Spent in Each Metastate Is a Subject-Specific, Heritable Measure." (vidaurre-smith-woolrich-2017-pnas.pdf, `time_spent_each_metastate_subject_specific_heritable`)
  - weaker: "the proportion of time spent in each metastate ... we could also expect them to be very subject-specific measures." (vidaurre-smith-woolrich-2017-pnas.pdf, `time_spent_in_metastates_associated_with_behavioral_traits`)
  - weaker: "transition probabilities (although estimated in the HMM at the group level) can vary across subjects" (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probabilities_vary_across_subjects`)
- **claim_2** (claim), `combined`: The temporal granularity of state transitions—not just static network identity—is a meaningful neural signal.
  - *Why together:* P21 shows that transitions among states are structured rather than random, and P22 shows those transition probabilities systematically relate to brain-network similarity, so the temporal transition structure carries neural information beyond static state labels alone. (joins transition_probabilities_not_random, transition_probability_depends_on_fc_similarity)
  - weaker: "To confirm that these brain states are consistent with coordinated fluctuations at these rapid time scales, we performed a follow up analysis using the inferred state time courses." (baker-elife-2014.pdf, `follow_up_analysis_inferred_state_time_courses`)
  - weaker: "these time scales were not found for control surrogate data ... demonstrating that within-network functional connectivity is underpinned by neuronal dynamics that fluctuate much more rapidly than has previously been shown." (baker-elife-2014.pdf, `rapid_neuronal_dynamics_underpin_connectivity`)
  - weaker: "the state time courses provide a meaningful window on the underlying network dynamics by indicating the most dominant state at each point in time." (baker-elife-2014.pdf, `state_time_courses_meaningful_window`)
  - weaker: "By modeling these fluctuations using the fractional occupancy time course computed at a range of different window widths, we show that they are best described by sub-second temporal dynamics with coordinated fluctuations on the order of 200-400 ms." (baker-elife-2014.pdf, `sub_second_temporal_dynamics`)
  - weaker: "By assessing temporal changes in the occurrence of these states, we demonstrate that within-network functional connectivity is underpinned by coordinated neuronal dynamics that fluctuate much more rapidly than has previously been shown." (baker-elife-2014.pdf, `within_network_connectivity_rapid_fluctuations`)
  - weaker: "By assessing temporal changes in the occurrence of these states, we demonstrated that within-network functional connectivity is underpinned by neuronal dynamics that fluctuate much more rapidly than has previously been shown." (baker-elife-2014.pdf, `within_network_connectivity_rapid_fluctuations`)
  - weaker: "The brain transitions between networks in a manner that is stochastic yet not completely random." (vidaurre-smith-woolrich-2017-pnas.pdf, `brain_transitions_stochastic_not_random`)
  - weaker: "between-state correlations that are extremely high (with absolute values over 0.5 and often close to 1.0), indicating an exceptionally clear hierarchical organization of the brain dynamics" (vidaurre-smith-woolrich-2017-pnas.pdf, `hierarchical_organization_brain_dynamics`)
  - weaker: "the spontaneous transitions between networks of interacting brain areas are predictable." (vidaurre-smith-woolrich-2017-pnas.pdf, `predictable_spontaneous_transitions`)
  - weaker: "highlights the hierarchically organized temporal nature of resting-state networks of interacting brain areas, characterizing its properties in a large cohort of subjects and relating its cross-subject variability to behavior and heritability." (vidaurre-smith-woolrich-2017-pnas.pdf, `resting_state_networks_hierarchically_organized_temporal_nature`)
  - weaker: "We used the temporal structure of the inferred brain states to reveal that the temporal organization of brain activity is, while stochastic, not completely random." (vidaurre-smith-woolrich-2017-pnas.pdf, `temporal_organization_not_completely_random`)
  - weaker: "The evidence of temporal organization of large-scale network states in the resting brain adds to previous evidence at the microscale in both task (5) and rest (6), suggesting that this is a general characteristic of activity in human cognition that exists at a wide range of spatiotemporal scales." (vidaurre-smith-woolrich-2017-pnas.pdf, `temporal_organization_resting_brain`)
  - weaker: "Transitions between brain networks are not random, giving rise to two very distinct sets of states, which are referred to as metastates. (A) Transition probability matrix (Top Left) indicates the probability of transitioning from any state to another, showing that some transitions are much more likely than others." (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probabilities_not_random`)
  - weaker: "the probability of transition between states heavily depends on how similar the brain networks in those states are ... suggesting that changes at the level of connectivity are smoother than changes at the level of absolute activation" (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probability_depends_on_fc_similarity`)
  - weaker: "clustering analysis reveals unanticipated FC states that in part diverge strongly from stationary connectivity patterns and challenge current descriptions of interactions between large-scale networks." (allen-cerebralcortex-2014.pdf, `unanticipated_fc_states`)

### Partly: the passages are weaker, narrower or only related: 11

- **claim_0** (claim), `partly`: Across transdiagnostic dimensions of cognitive flexibility, including ASD repetitive behaviour, ADHD inattention, and depressive rumination, transition-graph entropy of HMM-derived brain states during naturalistic viewing is a stronger predictor of dimensional trait variation than fractional occupancy of any single state.
  - weaker: "the relationship between FO and behavioral traits was found to be statistically significant" (vidaurre-smith-woolrich-2017-pnas.pdf, `fractional_occupancy_behavior_relationship`)
  - weaker: "the metastates' FO would be better predicted by the behavioral traits than by the individual states' FO" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_fo_better_than_state_fo_question`)
- **claim_1** (claim), `partly`: Metastate-transition profiles are heritable.
  - weaker: "relating its cross-subject variability to behavior and heritability." (vidaurre-smith-woolrich-2017-pnas.pdf, `cross_subject_variability_related_to_heritability`)
  - weaker: "identical twins, followed by nonidentical twins and then nontwin siblings, all have a closer metastate profile than unrelated individuals." (vidaurre-smith-woolrich-2017-pnas.pdf, `familial_gradient_metastate_profile_similarity`)
  - weaker: "the proportion of time spent in each metastate is very subject-specific and significantly heritable." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_occupancy_subject_specific`)
  - weaker: "due to the heritability of the metastate profile" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_profile_heritability`)
  - weaker: "the time spent in each metastate is subject-specific, is heritable, and relates to behavior." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_time_subject_specific_heritable_behavior`)
  - weaker: "Metastates and states are heritable" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastates_and_states_are_heritable`)
  - weaker: "relates to behavior, is heritable, and is reproducible" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastates_functional_separation`)
  - weaker: "both the states' FO and the metastates' FO are also highly heritable." (vidaurre-smith-woolrich-2017-pnas.pdf, `states_and_metastates_fo_highly_heritable`)
  - weaker: "the proportion of time that a subject spends in each brain network and metastate is a consistent subject-specific measure, is heritable" (vidaurre-smith-woolrich-2017-pnas.pdf, `time_in_network_and_metastate_subject_specific`)
  - weaker: "Time Spent in Each Metastate Is a Subject-Specific, Heritable Measure." (vidaurre-smith-woolrich-2017-pnas.pdf, `time_spent_each_metastate_subject_specific_heritable`)
- **claim_1** (claim), `partly`: Metastate-transition profiles predict behavioural traits including intelligence and personality.
  - weaker: "more occupancy of the cognitive metastate tends to relate to positive traits, particularly to cognitive performance and satisfaction." (vidaurre-smith-woolrich-2017-pnas.pdf, `cognitive_metastate_occupancy_positive_traits`)
  - weaker: "relating its cross-subject variability to behavior and heritability." (vidaurre-smith-woolrich-2017-pnas.pdf, `cross_subject_variability_related_to_heritability`)
  - weaker: "we can also significantly predict the occupancy using behavioral information of the subject." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_occupancy_predicted_by_behavior`)
  - weaker: "the time spent in each metastate is subject-specific, is heritable, and relates to behavior." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_time_subject_specific_heritable_behavior`)
  - weaker: "relates to behavior, is heritable, and is reproducible" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastates_functional_separation`)
  - weaker: "This analysis illustrates that the prediction for the metastate is higher than any of the single states separately (P < 0.001), suggesting that the metastates are not only subject-specific but also relevant to behavior." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastates_subject_specific_and_behavior_relevant`)
  - weaker: "there is a tendency of the positive traits to correlate with the FO of the higher order cognitive metastate." (vidaurre-smith-woolrich-2017-pnas.pdf, `positive_traits_correlate_higher_order_cognitive_metastate_fo`)
  - weaker: "FO of the higher order cognition metastate is, in general, positively correlated with positive traits" (vidaurre-smith-woolrich-2017-pnas.pdf, `positive_traits_correlate_higher_order_cognitive_metastate_fo`)
  - weaker: "shows a significant relationship with cognitive traits." (vidaurre-smith-woolrich-2017-pnas.pdf, `time_in_network_and_metastate_subject_specific`)
  - weaker: "the proportion of time spent in each metastate is associated with behavioral traits" (vidaurre-smith-woolrich-2017-pnas.pdf, `time_spent_in_metastates_associated_with_behavioral_traits`)
- **rel_1** (relationship), `partly`: transition-graph entropy is a stronger predictor of dimensional trait variation than fractional occupancy of a single state
  - weaker: "the relationship between FO and behavioral traits was found to be statistically significant" (vidaurre-smith-woolrich-2017-pnas.pdf, `fractional_occupancy_behavior_relationship`)
  - weaker: "the metastates' FO would be better predicted by the behavioral traits than by the individual states' FO" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_fo_better_than_state_fo_question`)
- **rel_1** (mechanism step), `partly`: transition-graph entropy captures brain-state transition dynamics
  - weaker: "the transition probability matrix" (vidaurre-smith-woolrich-2017-pnas.pdf, `fo_correlations_indicate_metastate_structure`)
  - weaker: "the same two metastates that were apparent in the sequencing of brain networks" (vidaurre-smith-woolrich-2017-pnas.pdf, `occupancies_dominant_mode_matches_metastates`)
- **rel_1** (mechanism step), `partly`: brain-state transition dynamics constitute a property of transdiagnostic dimensions of cognitive flexibility
  - weaker: "the relationship between FO and behavioral traits was found to be statistically significant" (vidaurre-smith-woolrich-2017-pnas.pdf, `fractional_occupancy_behavior_relationship`)
  - weaker: "this would show that the metastates are behaviorally relevant above and beyond the underlying brain states" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_fo_better_than_state_fo_question`)
  - weaker: "the same two metastates that were apparent in the sequencing of brain networks" (vidaurre-smith-woolrich-2017-pnas.pdf, `occupancies_dominant_mode_matches_metastates`)
- **rel_3** (relationship), `partly`: metastate-transition profiles are subject-specific to subject identity
  - weaker: "identical twins, followed by nonidentical twins and then nontwin siblings, all have a closer metastate profile than unrelated individuals." (vidaurre-smith-woolrich-2017-pnas.pdf, `familial_gradient_metastate_profile_similarity`)
  - weaker: "much larger transition probabilities from metastate 2 to metastate 1 in the first group, and the opposite in the second group." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_1_high_occupancy_group_has_larger_2_to_1_transitions`)
  - weaker: "the proportion of time spent in each metastate is very subject-specific and significantly heritable." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_occupancy_subject_specific`)
  - weaker: "many of the differences were actually due to the heritability of the metastate profile" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_profile_heritability`)
  - weaker: "the time spent in each metastate is subject-specific, is heritable, and relates to behavior." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_time_subject_specific_heritable_behavior`)
  - weaker: "the metastates are not only subject-specific but also relevant to behavior." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastates_subject_specific_and_behavior_relevant`)
  - weaker: "the proportion of time that a subject spends in each brain network and metastate is a consistent subject-specific measure" (vidaurre-smith-woolrich-2017-pnas.pdf, `time_in_network_and_metastate_subject_specific`)
  - weaker: "Time Spent in Each Metastate Is a Subject-Specific, Heritable Measure." (vidaurre-smith-woolrich-2017-pnas.pdf, `time_spent_each_metastate_subject_specific_heritable`)
  - weaker: "transition probabilities (although estimated in the HMM at the group level) can vary across subjects" (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probabilities_vary_across_subjects`)
- **rel_4** (relationship), `partly`: metastate-transition profiles are associated with heritability
  - weaker: "relating its cross-subject variability to behavior and heritability." (vidaurre-smith-woolrich-2017-pnas.pdf, `cross_subject_variability_related_to_heritability`)
  - weaker: "identical twins, followed by nonidentical twins and then nontwin siblings, all have a closer metastate profile than unrelated individuals." (vidaurre-smith-woolrich-2017-pnas.pdf, `familial_gradient_metastate_profile_similarity`)
  - weaker: "the proportion of time spent in each metastate is very subject-specific and significantly heritable." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_occupancy_heritable`)
  - weaker: "many of the differences were actually due to the heritability of the metastate profile" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_profile_heritability`)
  - weaker: "the time spent in each metastate is subject-specific, is heritable, and relates to behavior." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_time_subject_specific_heritable_behavior`)
  - weaker: "Metastates and states are heritable" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastates_and_states_are_heritable`)
  - weaker: "related subjects had a more similar metastate profile than nonrelated subjects." (vidaurre-smith-woolrich-2017-pnas.pdf, `related_subjects_more_similar_metastate_profiles`)
  - weaker: "both the states' FO and the metastates' FO are also highly heritable." (vidaurre-smith-woolrich-2017-pnas.pdf, `states_and_metastates_fo_highly_heritable`)
  - weaker: "the proportion of time that a subject spends in each brain network and metastate is a consistent subject-specific measure, is heritable," (vidaurre-smith-woolrich-2017-pnas.pdf, `time_in_network_and_metastate_heritable`)
  - weaker: "Time Spent in Each Metastate Is a Subject-Specific, Heritable Measure." (vidaurre-smith-woolrich-2017-pnas.pdf, `time_spent_each_metastate_subject_specific_heritable`)
- **rel_5** (relationship), `partly`: metastate-transition profiles predict behavioural traits
  - weaker: "more occupancy of the cognitive metastate tends to relate to positive traits, particularly to cognitive performance and satisfaction." (vidaurre-smith-woolrich-2017-pnas.pdf, `cognitive_metastate_occupancy_positive_traits`)
  - weaker: "relating its cross-subject variability to behavior and heritability." (vidaurre-smith-woolrich-2017-pnas.pdf, `cross_subject_variability_related_to_behavior`)
  - weaker: "the relationship between FO and behavioral traits was found to be statistically significant" (vidaurre-smith-woolrich-2017-pnas.pdf, `fractional_occupancy_behavior_relationship`)
  - weaker: "the time spent in each metastate is subject-specific, is heritable, and relates to behavior." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_time_subject_specific_heritable_behavior`)
  - weaker: "relates to behavior, is heritable, and is reproducible" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastates_functional_separation`)
  - weaker: "the metastates are not only subject-specific but also relevant to behavior." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastates_subject_specific_and_behavior_relevant`)
  - weaker: "positive traits to correlate with the FO of the higher order cognitive metastate." (vidaurre-smith-woolrich-2017-pnas.pdf, `positive_traits_correlate_higher_order_cognitive_metastate_fo`)
  - weaker: "FO of the higher order cognition metastate is, in general, positively correlated with positive traits" (vidaurre-smith-woolrich-2017-pnas.pdf, `positive_traits_correlate_higher_order_cognitive_metastate_fo`)
  - weaker: "the proportion of time that a subject spends in each brain network and metastate ... shows a significant relationship with cognitive traits." (vidaurre-smith-woolrich-2017-pnas.pdf, `time_in_network_and_metastate_related_to_cognitive_traits`)
  - weaker: "the proportion of time spent in each metastate is associated with behavioral traits" (vidaurre-smith-woolrich-2017-pnas.pdf, `time_spent_in_metastates_associated_with_behavioral_traits`)
- **rel_5** (mechanism step), `partly`: metastate-transition profiles predict intelligence
  - weaker: "particularly to cognitive performance" (vidaurre-smith-woolrich-2017-pnas.pdf, `cognitive_metastate_occupancy_positive_traits`)
  - weaker: "relating its cross-subject variability to behavior and heritability." (vidaurre-smith-woolrich-2017-pnas.pdf, `cross_subject_variability_related_to_behavior`)
  - weaker: "the relationship between FO and behavioral traits was found to be statistically significant" (vidaurre-smith-woolrich-2017-pnas.pdf, `fractional_occupancy_behavior_relationship`)
  - weaker: "the time spent in each metastate is subject-specific, is heritable, and relates to behavior." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_time_subject_specific_heritable_behavior`)
  - weaker: "relates to behavior, is heritable, and is reproducible" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastates_functional_separation`)
  - weaker: "the metastates are not only subject-specific but also relevant to behavior." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastates_subject_specific_and_behavior_relevant`)
  - weaker: "positive traits to correlate with the FO of the higher order cognitive metastate." (vidaurre-smith-woolrich-2017-pnas.pdf, `positive_traits_correlate_higher_order_cognitive_metastate_fo`)
  - weaker: "FO of the higher order cognition metastate is, in general, positively correlated with positive traits" (vidaurre-smith-woolrich-2017-pnas.pdf, `positive_traits_correlate_higher_order_cognitive_metastate_fo`)
  - weaker: "the proportion of time that a subject spends in each brain network and metastate ... shows a significant relationship with cognitive traits." (vidaurre-smith-woolrich-2017-pnas.pdf, `time_in_network_and_metastate_related_to_cognitive_traits`)
- **rel_5** (mechanism step), `partly`: metastate-transition profiles predict personality
  - weaker: "relate to positive traits" (vidaurre-smith-woolrich-2017-pnas.pdf, `cognitive_metastate_occupancy_positive_traits`)
  - weaker: "relating its cross-subject variability to behavior and heritability." (vidaurre-smith-woolrich-2017-pnas.pdf, `cross_subject_variability_related_to_behavior`)
  - weaker: "the relationship between FO and behavioral traits was found to be statistically significant" (vidaurre-smith-woolrich-2017-pnas.pdf, `fractional_occupancy_behavior_relationship`)
  - weaker: "the time spent in each metastate is subject-specific, is heritable, and relates to behavior." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_time_subject_specific_heritable_behavior`)
  - weaker: "relates to behavior, is heritable, and is reproducible" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastates_functional_separation`)
  - weaker: "the metastates are not only subject-specific but also relevant to behavior." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastates_subject_specific_and_behavior_relevant`)
  - weaker: "positive traits to correlate with the FO of the higher order cognitive metastate." (vidaurre-smith-woolrich-2017-pnas.pdf, `positive_traits_correlate_higher_order_cognitive_metastate_fo`)
  - weaker: "positively correlated with positive traits" (vidaurre-smith-woolrich-2017-pnas.pdf, `positive_traits_correlate_higher_order_cognitive_metastate_fo`)
  - weaker: "the proportion of time spent in each metastate is associated with behavioral traits" (vidaurre-smith-woolrich-2017-pnas.pdf, `time_spent_in_metastates_associated_with_behavioral_traits`)

### Supported: a passage states it: 7

- **claim_1** (claim), `supported`: HMM transitions between large-scale brain networks are non-random.
  - states: "The brain transitions between networks in a manner that is stochastic yet not completely random." (vidaurre-smith-woolrich-2017-pnas.pdf, `brain_transitions_stochastic_not_random`)
  - states: "this nonrandom sequencing of brain networks is itself hierarchically organized" (vidaurre-smith-woolrich-2017-pnas.pdf, `hierarchical_metastate_organization`)
  - weaker: "there is a hierarchical organization of the brain networks into two major metastates" (vidaurre-smith-woolrich-2017-pnas.pdf, `hierarchical_organization_two_metastates`)
  - states: "transitions are more probable within, than between, metastates." (vidaurre-smith-woolrich-2017-pnas.pdf, `hierarchy_of_two_metastates`)
  - states: "We find that transitions between different brain networks do not occur in complete randomness; instead, certain networks are much more likely to follow others in time." (vidaurre-smith-woolrich-2017-pnas.pdf, `nonrandom_network_transitions`)
  - states: "the spontaneous transitions between networks of interacting brain areas are predictable." (vidaurre-smith-woolrich-2017-pnas.pdf, `predictable_spontaneous_transitions`)
  - weaker: "we focus on the temporal organization of the dynamics of the resting-state networks, and discover a temporal hierarchy" (vidaurre-smith-woolrich-2017-pnas.pdf, `temporal_hierarchy_two_metastates`)
  - weaker: "The evidence of temporal organization of large-scale network states in the resting brain" (vidaurre-smith-woolrich-2017-pnas.pdf, `temporal_organization_resting_brain`)
  - states: "Transitions between brain networks are not random ... showing that some transitions are much more likely than others." (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probabilities_not_random`)
  - states: "indicating that the brain tends to cycle between brain networks within a metastate, with less frequent transitions between them" (vidaurre-smith-woolrich-2017-pnas.pdf, `within_metastate_cycling`)
- **claim_1** (claim), `supported`: HMM transitions between large-scale brain networks are structured into metastates.
  - states: "this nonrandom sequencing of brain networks is itself hierarchically organized, and strikingly reveals two sets of brain networks, or metastates, that the brain has a tendency to cycle within, with sporadic cycling between them." (vidaurre-smith-woolrich-2017-pnas.pdf, `hierarchical_metastate_organization`)
  - states: "there is a hierarchical organization of the brain networks into two major metastates" (vidaurre-smith-woolrich-2017-pnas.pdf, `hierarchical_organization_two_metastates`)
  - states: "the network activity is highly organized into a hierarchy of two distinct metastates, such that transitions are more probable within, than between, metastates." (vidaurre-smith-woolrich-2017-pnas.pdf, `hierarchy_of_two_metastates`)
  - weaker: "In this work, the HMM has been able to reveal a strong hierarchical structure in the data, represented by metastates." (vidaurre-smith-woolrich-2017-pnas.pdf, `hmm_reveals_hierarchical_structure`)
  - weaker: "much larger transition probabilities from metastate 2 to metastate 1 in the first group, and the opposite in the second group." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_1_high_occupancy_group_has_larger_2_to_1_transitions`)
  - weaker: "We find that transitions between different brain networks do not occur in complete randomness; instead, certain networks are much more likely to follow others in time." (vidaurre-smith-woolrich-2017-pnas.pdf, `nonrandom_network_transitions`)
  - states: "discover a temporal hierarchy in which brain networks are organized into two distinct sets, or metastates." (vidaurre-smith-woolrich-2017-pnas.pdf, `temporal_hierarchy_two_metastates`)
  - weaker: "The evidence of temporal organization of large-scale network states in the resting brain" (vidaurre-smith-woolrich-2017-pnas.pdf, `temporal_organization_resting_brain`)
  - states: "giving rise to two very distinct sets of states, which are referred to as metastates" (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probabilities_not_random`)
  - states: "indicating that the brain tends to cycle between brain networks within a metastate, with less frequent transitions between them" (vidaurre-smith-woolrich-2017-pnas.pdf, `within_metastate_cycling`)
- **claim_2** (claim), `supported`: Whole-brain neural activity organises into fast transient states with sub-second dwell times in MEG.
  - weaker: "identify brain states in MEG data ... fluctuate at time scales two orders of magnitude faster than has previously been shown" (baker-elife-2014.pdf, `brain_states_fluctuate_two_orders_faster`)
  - weaker: "these brain states are consistent with coordinated fluctuations at these rapid time scales" (baker-elife-2014.pdf, `follow_up_analysis_inferred_state_time_courses`)
  - weaker: "infers a number of discrete brain states that recur at different points in time." (baker-elife-2014.pdf, `hmm_methodology_inferring_discrete_brain_states`)
  - weaker: "these time scales were not found for control surrogate data ... demonstrating that within-network functional connectivity is underpinned by neuronal dynamics that fluctuate much more rapidly than has previously been shown." (baker-elife-2014.pdf, `rapid_neuronal_dynamics_underpin_connectivity`)
  - weaker: "MEG recordings from the brains of nine healthy subjects revealed that individual resting state networks were typically stable for only 100 ms to 200 ms." (baker-elife-2014.pdf, `resting_state_networks_stable_100_to_200_ms`)
  - states: "identified short-lived (100-200 ms) states that represent unique spatiotemporal patterns of neural activity." (baker-elife-2014.pdf, `short_lived_states_identified`)
  - weaker: "identifies transient networks of brain activity" (baker-elife-2014.pdf, `study_identifies_transient_networks`)
  - weaker: "best described by sub-second temporal dynamics with coordinated fluctuations on the order of 200-400 ms." (baker-elife-2014.pdf, `sub_second_temporal_dynamics`)
  - states: "reveal transient (100-200 ms) brain states with spatial topographies similar to those of well-known resting state networks." (baker-elife-2014.pdf, `transient_brain_states_100_200_ms`)
  - states: "whole brain spontaneous activity may be broken down into a set of distinct connectivity patterns that appear to be stable for periods of 100-200 ms." (baker-elife-2014.pdf, `whole_brain_activity_distinct_connectivity_patterns`)
  - weaker: "By assessing temporal changes in the occurrence of these states, we demonstrate that within-network functional connectivity is underpinned by coordinated neuronal dynamics that fluctuate much more rapidly than has previously been shown." (baker-elife-2014.pdf, `within_network_connectivity_rapid_fluctuations`)
  - weaker: "By assessing temporal changes in the occurrence of these states, we demonstrated that within-network functional connectivity is underpinned by neuronal dynamics that fluctuate much more rapidly than has previously been shown." (baker-elife-2014.pdf, `within_network_connectivity_rapid_fluctuations`)
  - weaker: "Transitions between brain networks are not random, giving rise to two very distinct sets of states, which are referred to as metastates. (A) Transition probability matrix (Top Left) indicates the probability of transitioning from any state to another, showing that some transitions are much more likely than others." (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probabilities_not_random`)
  - weaker: "the probability of transition between states heavily depends on how similar the brain networks in those states are" (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probability_depends_on_fc_similarity`)
  - weaker: "clustering analysis reveals unanticipated FC states that in part diverge strongly from stationary connectivity patterns" (allen-cerebralcortex-2014.pdf, `unanticipated_fc_states`)
- **rel_2** (relationship), `supported`: HMM transitions between large-scale brain networks are structured into metastates
  - weaker: "The brain transitions between networks in a manner that is stochastic yet not completely random." (vidaurre-smith-woolrich-2017-pnas.pdf, `brain_transitions_stochastic_not_random`)
  - weaker: "Hierarchical clustering (illustrated above the FO correlation matrix) confirms this result." (vidaurre-smith-woolrich-2017-pnas.pdf, `hierarchical_clustering_confirms_metastates`)
  - states: "Further, this nonrandom sequencing of brain networks is itself hierarchically organized, and strikingly reveals two sets of brain networks, or metastates, that the brain has a tendency to cycle within, with sporadic cycling between them." (vidaurre-smith-woolrich-2017-pnas.pdf, `hierarchical_metastate_organization`)
  - states: "More specifically, there is a hierarchical organization of the brain networks into two major metastates, whose functional attributes are well separated, such that one metastate covers regions that correspond to the sensorimotor systems and perception, whereas the other relates to high cognitive functions." (vidaurre-smith-woolrich-2017-pnas.pdf, `hierarchical_organization_two_metastates`)
  - states: "More specifically, the network activity is highly organized into a hierarchy of two distinct metastates, such that transitions are more probable within, than between, metastates." (vidaurre-smith-woolrich-2017-pnas.pdf, `hierarchy_of_two_metastates`)
  - weaker: "In this work, the HMM has been able to reveal a strong hierarchical structure in the data, represented by metastates." (vidaurre-smith-woolrich-2017-pnas.pdf, `hmm_reveals_hierarchical_structure`)
  - weaker: "We find that transitions between different brain networks do not occur in complete randomness; instead, certain networks are much more likely to follow others in time." (vidaurre-smith-woolrich-2017-pnas.pdf, `nonrandom_network_transitions`)
  - weaker: "We address the important question of the temporal organization of large-scale brain networks, finding that the spontaneous transitions between networks of interacting brain areas are predictable." (vidaurre-smith-woolrich-2017-pnas.pdf, `predictable_spontaneous_transitions`)
  - states: "In this study, we focus on the temporal organization of the dynamics of the resting-state networks, and discover a temporal hierarchy in which brain networks are organized into two distinct sets, or metastates." (vidaurre-smith-woolrich-2017-pnas.pdf, `temporal_hierarchy_two_metastates`)
  - weaker: "The evidence of temporal organization of large-scale network states in the resting brain adds to previous evidence at the microscale in both task (5) and rest (6), suggesting that this is a general characteristic of activity in human cognition that exists at a wide range of spatiotemporal scales." (vidaurre-smith-woolrich-2017-pnas.pdf, `temporal_organization_resting_brain`)
  - states: "Transitions between brain networks are not random, giving rise to two very distinct sets of states, which are referred to as metastates. ... showing that some transitions are much more likely than others." (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probabilities_not_random`)
  - states: "indicating that the brain tends to cycle between brain networks within a metastate, with less frequent transitions between them" (vidaurre-smith-woolrich-2017-pnas.pdf, `within_metastate_cycling`)
- **rel_6** (relationship), `supported`: whole-brain neural activity organises into fast transient states
  - weaker: "identify brain states in MEG data ... fluctuate at time scales two orders of magnitude faster than has previously been shown" (baker-elife-2014.pdf, `brain_states_fluctuate_two_orders_faster`)
  - weaker: "these brain states are consistent with coordinated fluctuations at these rapid time scales" (baker-elife-2014.pdf, `follow_up_analysis_inferred_state_time_courses`)
  - weaker: "infers a number of discrete brain states that recur at different points in time" (baker-elife-2014.pdf, `hmm_methodology_inferring_discrete_brain_states`)
  - states: "we identified short-lived (100-200 ms) states that represent unique spatiotemporal patterns of neural activity" (baker-elife-2014.pdf, `short_lived_states_identified`)
  - weaker: "identifies transient networks of brain activity" (baker-elife-2014.pdf, `study_identifies_transient_networks`)
  - states: "we reveal transient (100-200 ms) brain states with spatial topographies similar to those of well-known resting state networks" (baker-elife-2014.pdf, `transient_brain_states_100_200_ms`)
  - weaker: "whole brain spontaneous activity may be broken down into a set of distinct connectivity patterns that appear to be stable for periods of 100-200 ms" (baker-elife-2014.pdf, `whole_brain_activity_distinct_connectivity_patterns`)
  - weaker: "an exceptionally clear hierarchical organization of the brain dynamics, with the states divided into two sets, or metastates" (vidaurre-smith-woolrich-2017-pnas.pdf, `hierarchical_organization_brain_dynamics`)
  - weaker: "the temporal structure of the inferred brain states ... the temporal organization of brain activity is, while stochastic, not completely random" (vidaurre-smith-woolrich-2017-pnas.pdf, `temporal_organization_not_completely_random`)
  - weaker: "The evidence of temporal organization of large-scale network states in the resting brain ... suggesting that this is a general characteristic of activity in human cognition that exists at a wide range of spatiotemporal scales" (vidaurre-smith-woolrich-2017-pnas.pdf, `temporal_organization_resting_brain`)
- **rel_7** (relationship), `supported`: fast transient states have sub-second dwell times
  - weaker: "brain states in MEG data that correspond to established RSNs, and which fluctuate at time scales two orders of magnitude faster than has previously been shown" (baker-elife-2014.pdf, `brain_states_fluctuate_two_orders_faster`)
  - states: "individual resting state networks were typically stable for only 100 ms to 200 ms" (baker-elife-2014.pdf, `resting_state_networks_stable_100_to_200_ms`)
  - states: "identified short-lived (100-200 ms) states" (baker-elife-2014.pdf, `short_lived_states_identified`)
  - weaker: "best described by sub-second temporal dynamics with coordinated fluctuations on the order of 200-400 ms" (baker-elife-2014.pdf, `sub_second_temporal_dynamics`)
  - states: "reveal transient (100-200 ms) brain states" (baker-elife-2014.pdf, `transient_brain_states_100_200_ms`)
  - states: "distinct connectivity patterns that appear to be stable for periods of 100-200 ms" (baker-elife-2014.pdf, `whole_brain_activity_distinct_connectivity_patterns`)
- **rel_8** (relationship), `supported`: temporal granularity of state transitions is meaningful neural signal
  - weaker: "identify brain states in MEG data that correspond to established RSNs, and which fluctuate at time scales two orders of magnitude faster than has previously been shown." (baker-elife-2014.pdf, `brain_states_fluctuate_two_orders_faster`)
  - weaker: "these time scales were not found for control surrogate data, where the fast network interactions were replaced by uncorrelated noise ... demonstrating that within-network functional connectivity is underpinned by neuronal dynamics that fluctuate much more rapidly than has previously been shown." (baker-elife-2014.pdf, `rapid_neuronal_dynamics_underpin_connectivity`)
  - weaker: "identified short-lived (100-200 ms) states that represent unique spatiotemporal patterns of neural activity." (baker-elife-2014.pdf, `short_lived_states_identified`)
  - states: "the state time courses provide a meaningful window on the underlying network dynamics by indicating the most dominant state at each point in time." (baker-elife-2014.pdf, `state_time_courses_meaningful_window`)
  - weaker: "they are best described by sub-second temporal dynamics with coordinated fluctuations on the order of 200-400 ms." (baker-elife-2014.pdf, `sub_second_temporal_dynamics_200_400_ms`)
  - weaker: "Using a novel approach that identifies the points in time at which unique patterns of activity recur, we reveal transient (100-200 ms) brain states with spatial topographies similar to those of well-known resting state networks." (baker-elife-2014.pdf, `transient_brain_states_100_200_ms`)
  - states: "By assessing temporal changes in the occurrence of these states, we demonstrate that within-network functional connectivity is underpinned by coordinated neuronal dynamics that fluctuate much more rapidly than has previously been shown." (baker-elife-2014.pdf, `within_network_connectivity_rapid_fluctuations`)
  - states: "By assessing temporal changes in the occurrence of these states, we demonstrated that within-network functional connectivity is underpinned by neuronal dynamics that fluctuate much more rapidly than has previously been shown." (baker-elife-2014.pdf, `within_network_connectivity_rapid_fluctuations`)
  - states: "The brain transitions between networks in a manner that is stochastic yet not completely random." (vidaurre-smith-woolrich-2017-pnas.pdf, `brain_transitions_stochastic_not_random`)
  - states: "the temporal organization of large-scale brain networks, finding that the spontaneous transitions between networks of interacting brain areas are predictable." (vidaurre-smith-woolrich-2017-pnas.pdf, `predictable_spontaneous_transitions`)
  - states: "The evidence of temporal organization of large-scale network states in the resting brain ... suggesting that this is a general characteristic of activity in human cognition that exists at a wide range of spatiotemporal scales." (vidaurre-smith-woolrich-2017-pnas.pdf, `temporal_organization_resting_brain`)
  - states: "Transitions between brain networks are not random ... showing that some transitions are much more likely than others." (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probabilities_not_random`)
  - weaker: "the probability of transition between states heavily depends on how similar the brain networks in those states are ... suggesting that changes at the level of connectivity are smoother than changes at the level of absolute activation" (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probability_depends_on_fc_similarity`)
  - weaker: "unanticipated FC states that in part diverge strongly from stationary connectivity patterns" (allen-cerebralcortex-2014.pdf, `unanticipated_fc_states`)

### New relationships, by support

- supported: none
- partly: rel_1 (transition-graph entropy is a stronger predictor of dimensional trait variation than fractional occupancy of a single state); rel_5 (metastate-transition profiles predict behavioural traits)
- unsupported: none
- unjudged: none
- openly_untested: none

## Version 4

- CAI-support: 0.86 (19 of 22): 17 supported, 2 combined, 0 opposite, 3 partly, 0 not found
- ICR: 0.67 (6 of 9)
- Novelty: 0.22 (2 of 9)

### Statements about the evidence (outside the ratio): 13

- **claim_0** (claim), `combined`: The accepted comparator result is restricted to broad traits in resting-state fMRI.
  - *Why together:* P2 reports the comparator result only in the setting of predicting behavior-related traits, and P3 identifies the data as resting-state fMRI from the HCP; together they limit that accepted comparator result to that resting-state trait-prediction context. (joins metastate_prediction_higher_than_single_states, resting_state_fmri_hcp_820_subjects)
  - weaker: "the prediction for the metastate is higher than any of the single states separately (P < 0.001)" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_prediction_higher_than_single_states`)
  - weaker: "We used resting-state fMRI data from 820 subjects in the HCP (18) ." (vidaurre-smith-woolrich-2017-pnas.pdf, `resting_state_fmri_hcp_820_subjects`)
- **claim_0** (claim), `partly`: The accepted comparator result does not itself license transition-based superiority claims.
  - weaker: "the prediction for the metastate is higher than any of the single states separately (P < 0.001)" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_prediction_higher_than_single_states`)
- **claim_0** (claim), `partly`: The scientist's original transition-focused hypothesis remains untested here.
  - weaker: "the relationship between FO and behavioral traits was found to be statistically significant (P = 0.003; Methods)." (vidaurre-smith-woolrich-2017-pnas.pdf, `fractional_occupancy_behavior_relationship`)
  - weaker: "the prediction for the metastate is higher than any of the single states separately (P < 0.001)" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_prediction_higher_than_single_states`)
  - weaker: "the proportion of time spent in each metastate is associated with behavioral traits" (vidaurre-smith-woolrich-2017-pnas.pdf, `time_spent_in_metastates_associated_with_behavioral_traits`)
- **claim_0** (claim), `not_found`: This corpus does not define or compute transition-graph entropy.
  - No cited passage bears on it.
- **claim_0** (claim), `partly`: This corpus does not compare any transition-based metric against single-state fractional occupancy.
  - weaker: "the prediction for the metastate is higher than any of the single states separately (P < 0.001)" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_prediction_higher_than_single_states`)
- **claim_0** (claim), `partly`: This corpus does not test naturalistic viewing or validated transdiagnostic dimensions spanning ASD repetitive behaviour, ADHD inattention, and depressive rumination.
  - weaker: "the relationship between FO and behavioral traits was found to be statistically significant (P = 0.003; Methods)." (vidaurre-smith-woolrich-2017-pnas.pdf, `fractional_occupancy_behavior_relationship`)
  - weaker: "We used resting-state fMRI data from 820 subjects in the HCP (18) ." (vidaurre-smith-woolrich-2017-pnas.pdf, `resting_state_fmri_hcp_820_subjects`)
  - weaker: "the proportion of time spent in each metastate is associated with behavioral traits" (vidaurre-smith-woolrich-2017-pnas.pdf, `time_spent_in_metastates_associated_with_behavioral_traits`)
- **claim_0** (claim), `partly`: Any eventual transition-metric advantage would need to be shown beyond metastate occupancy/profile as well as beyond single-state occupancy.
  - weaker: "the prediction for the metastate is higher than any of the single states separately (P < 0.001)" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_prediction_higher_than_single_states`)
- **claim_1** (claim), `combined`: The results that metastate occupancy/profile measures are subject-specific across sessions, show familial/heritable structure, relate to broad behavioral/cognitive traits, and that transition probabilities vary across subjects should not be read as evidence that full transition profiles are stable person-specific markers.
  - *Why together:* Taken together, these passages support subject-specific, heritable, and behavior-related metastate FO/occupancy/profile results, and show only group-level evidence that transition probabilities vary across subject groups; they do not provide stable person-specific full transition profiles. (joins metastate_fos_consistent_across_sessions, metastate_occupancy_subject_specific, metastate_profile_heritability, time_spent_in_metastates_associated_with_behavioral_traits, transition_probabilities_vary_across_subjects)
  - weaker: "the metastate FOs are consistent across sessions and can be reliably predicted." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_fos_consistent_across_sessions`)
  - weaker: "the proportion of time spent in each metastate is very subject-specific and significantly heritable." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_occupancy_subject_specific`)
  - weaker: "many of the differences were actually due to the heritability of the metastate profile" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_profile_heritability`)
  - weaker: "the proportion of time spent in each metastate is associated with behavioral traits" (vidaurre-smith-woolrich-2017-pnas.pdf, `time_spent_in_metastates_associated_with_behavioral_traits`)
  - weaker: "transition probabilities (although estimated in the HMM at the group level) can vary across subjects" (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probabilities_vary_across_subjects`)
- **claim_1** (claim), `combined`: The results do not establish stable subject-specific full transition profiles.
  - *Why together:* P3 and P4 show cross-session consistency or subject-specificity for metastate FO/occupancy measures, while P8 discusses transition probabilities only as group-level estimates varying across subject groups; together this falls short of stable subject-specific full transition profiles. (joins metastate_fos_consistent_across_sessions, metastate_occupancy_subject_specific, transition_probabilities_vary_across_subjects)
  - weaker: "the metastate FOs are consistent across sessions and can be reliably predicted." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_fos_consistent_across_sessions`)
  - weaker: "the proportion of time spent in each metastate is very subject-specific and significantly heritable." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_occupancy_subject_specific`)
  - weaker: "transition probabilities (although estimated in the HMM at the group level) can vary across subjects" (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probabilities_vary_across_subjects`)
- **claim_1** (claim), `combined`: The results do not establish stronger claims that longer transition histories constrain future states.
  - *Why together:* P1 says the model is first-order Markov and ignores the path taken to the current state, and P7 reports transition results from that model; such results do not establish effects of longer transition histories. (joins markovian_transition_assumption, transition_probabilities_not_random)
  - weaker: "the probability to transition to another state depends only on the state that the system is in, and not on the path it took to get to its current state, that is, it is Markovian: P(s t |s 1 …s t-1 ) = P(s t | s t-1 ) = π t" (baker-elife-2014.pdf, `markovian_transition_assumption`)
  - weaker: "Transition probability matrix (Top Left) indicates the probability of transitioning from any state to another" (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probabilities_not_random`)
- **claim_2** (claim), `combined`: Taken together only as an indirect cross-paper rationale, the MEG finding and the resting-state fMRI finding do not establish a common mechanism.
  - *Why together:* The MEG paper explicitly says a causal link cannot be established, cautions against treating the short HMM lifetimes as properties of the underlying activity, and says the state assumption may be an oversimplification; P8 is a separate fMRI transition-similarity result. Together these are suggestive but do not establish a common mechanism. (joins causal_link_between_timescales_not_established, caution_interpreting_fast_switching, mutual_exclusivity_may_be_oversimplification, transition_probability_depends_on_fc_similarity)
  - weaker: "it is not possible to establish a causal link between these time scales" (baker-elife-2014.pdf, `causal_link_between_timescales_not_established`)
  - weaker: "we should be cautious in automatically interpreting the fast switching between states in the form of short life times as a property of the underlying spontaneous activity." (baker-elife-2014.pdf, `caution_interpreting_fast_switching`)
  - weaker: "While this assumption may be an oversimplification of the underlying network dynamics" (baker-elife-2014.pdf, `mutual_exclusivity_may_be_oversimplification`)
  - weaker: "the probability of transition between states heavily depends on how similar the brain networks in those states are (estimated using the correlation between the brain state functional connectivity matrices) but very little on the correlation between the brain state activation patterns" (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probability_depends_on_fc_similarity`)
- **claim_2** (claim), `partly`: Taken together only as an indirect cross-paper rationale, the MEG finding and the resting-state fMRI finding do not validate transition-graph entropy.
  - weaker: "whether infrequent transitions arise because these networks are anticorrelated at longer time scales, or that this anticorrelation arises due to these infrequent transitions" (baker-elife-2014.pdf, `causal_link_between_timescales_not_established`)
  - weaker: "the probability of transition between states heavily depends on how similar the brain networks in those states are (estimated using the correlation between the brain state functional connectivity matrices) but very little on the correlation between the brain state activation patterns" (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probability_depends_on_fc_similarity`)
- **claim_2** (claim), `partly`: Taken together only as an indirect cross-paper rationale, the MEG finding and the resting-state fMRI finding do not show superiority over occupancy-based measures.
  - weaker: "By modeling these fluctuations using the fractional occupancy time course computed at a range of different window widths, we show that they are best described by sub-second temporal dynamics with coordinated fluctuations on the order of 200-400 ms." (baker-elife-2014.pdf, `sub_second_temporal_dynamics_200_400_ms`)
  - weaker: "the probability of transition between states heavily depends on how similar the brain networks in those states are (estimated using the correlation between the brain state functional connectivity matrices) but very little on the correlation between the brain state activation patterns" (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probability_depends_on_fc_similarity`)

### Combined: no single passage states it, several together do: 2

- **claim_1** (claim), `combined`: The results support structured current-state-dependent dynamics in a first-order HMM.
  - *Why together:* P1 defines the HMM as first-order and current-state-dependent, and P7 shows that the estimated transition matrix is structured rather than random. (joins markovian_transition_assumption, transition_probabilities_not_random)
  - weaker: "the probability to transition to another state depends only on the state that the system is in, and not on the path it took to get to its current state, that is, it is Markovian: P(s t |s 1 …s t-1 ) = P(s t | s t-1 ) = π t" (baker-elife-2014.pdf, `markovian_transition_assumption`)
  - weaker: "showing that some transitions are much more likely than others." (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probabilities_not_random`)
  - weaker: "reveals two sets of states or metastates" (vidaurre-smith-woolrich-2017-pnas.pdf, `within_metastate_cycling_less_between`)
- **claim_2** (claim), `combined`: Taken together only as an indirect cross-paper rationale, the MEG finding and the resting-state fMRI finding make it plausible that temporal transition structure may carry information beyond static activation-pattern identity.
  - *Why together:* P4 shows rapidly recurring transient MEG states, P1 links state transitions to cross-network relationships while leaving causality unresolved, and P8 shows that transition probabilities depend much more on connectivity similarity than on activation-pattern similarity. Together, that makes it plausible that temporal transition structure may carry information beyond static activation-pattern identity. (joins causal_link_between_timescales_not_established, short_lived_states_identified, transition_probability_depends_on_fc_similarity)
  - weaker: "it is not possible to establish a causal link between these time scales (i.e., whether infrequent transitions arise because these networks are anticorrelated at longer time scales, or that this anticorrelation arises due to these infrequent transitions)." (baker-elife-2014.pdf, `causal_link_between_timescales_not_established`)
  - weaker: "we identified short-lived (100-200 ms) states that represent unique spatiotemporal patterns of neural activity." (baker-elife-2014.pdf, `short_lived_states_identified`)
  - weaker: "the probability of transition between states heavily depends on how similar the brain networks in those states are (estimated using the correlation between the brain state functional connectivity matrices) but very little on the correlation between the brain state activation patterns" (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probability_depends_on_fc_similarity`)

### Partly: the passages are weaker, narrower or only related: 3

- **claim_1** (claim), `partly`: In resting-state fMRI group-HMM analyses, HMM transitions show more within- than between-metastate cycling.
  - weaker: "giving rise to two very distinct sets of states, which are referred to as metastates." (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probabilities_not_random`)
  - weaker: "reveals two sets of states or metastates" (vidaurre-smith-woolrich-2017-pnas.pdf, `within_metastate_cycling_less_between`)
- **rel_1** (relationship), `partly`: transition-graph entropy is a stronger predictor of dimensional trait variation than fractional occupancy of a single state
  - weaker: "the relationship between FO and behavioral traits was found to be statistically significant (P = 0.003; Methods)." (vidaurre-smith-woolrich-2017-pnas.pdf, `fractional_occupancy_behavior_relationship`)
  - weaker: "This analysis illustrates that the prediction for the metastate is higher than any of the single states separately (P < 0.001), suggesting that the metastates are not only subject-specific but also relevant to behavior." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_prediction_higher_than_single_states`)
  - weaker: "Transitions between brain networks are not random, giving rise to two very distinct sets of states, which are referred to as metastates. (A) Transition probability matrix (Top Left) indicates the probability of transitioning from any state to another, showing that some transitions are much more likely than others." (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probabilities_not_random`)
- **rel_5** (relationship), `partly`: metastate occupancy/profile measures predict behavioural traits
  - weaker: "the relationship between FO and behavioral traits was found to be statistically significant (P = 0.003; Methods)." (vidaurre-smith-woolrich-2017-pnas.pdf, `fractional_occupancy_behavior_relationship`)
  - weaker: "suggesting that the metastates are not only subject-specific but also relevant to behavior." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_prediction_higher_than_single_states`)
  - weaker: "the proportion of time that a subject spends in each brain network and metastate ... shows a significant relationship with cognitive traits." (vidaurre-smith-woolrich-2017-pnas.pdf, `time_in_network_and_metastate_related_to_cognitive_traits`)
  - weaker: "the proportion of time spent in each metastate is associated with behavioral traits" (vidaurre-smith-woolrich-2017-pnas.pdf, `time_spent_in_metastates_associated_with_behavioral_traits`)

### Supported: a passage states it: 17

- **claim_0** (claim), `supported`: In resting-state fMRI, occupancy-based HMM summaries relate to broad behavioral and cognitive traits in the studied HCP cohort.
  - states: "the relationship between FO and behavioral traits was found to be statistically significant (P = 0.003; Methods)." (vidaurre-smith-woolrich-2017-pnas.pdf, `fractional_occupancy_behavior_relationship`)
  - weaker: "We used resting-state fMRI data from 820 subjects in the HCP (18) ." (vidaurre-smith-woolrich-2017-pnas.pdf, `resting_state_fmri_hcp_820_subjects`)
  - states: "the proportion of time spent in each metastate is associated with behavioral traits" (vidaurre-smith-woolrich-2017-pnas.pdf, `time_spent_in_metastates_associated_with_behavioral_traits`)
- **claim_0** (claim), `supported`: In resting-state fMRI, metastate occupancy/profile can outperform any single state's fractional occupancy for predicting broad behavioral and cognitive traits in the studied HCP cohort.
  - states: "the prediction for the metastate is higher than any of the single states separately (P < 0.001)" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_prediction_higher_than_single_states`)
  - weaker: "We used resting-state fMRI data from 820 subjects in the HCP (18) ." (vidaurre-smith-woolrich-2017-pnas.pdf, `resting_state_fmri_hcp_820_subjects`)
- **claim_1** (claim), `supported`: In resting-state fMRI group-HMM analyses, HMM transitions are non-random.
  - states: "Transitions between brain networks are not random, giving rise to two very distinct sets of states, which are referred to as metastates. ... showing that some transitions are much more likely than others." (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probabilities_not_random`)
  - weaker: "reveals two sets of states or metastates" (vidaurre-smith-woolrich-2017-pnas.pdf, `within_metastate_cycling_less_between`)
- **claim_1** (claim), `supported`: In resting-state fMRI group-HMM analyses, HMM transitions are organized into two metastates.
  - weaker: "there is a hierarchical organization of the brain networks into two major metastates" (vidaurre-smith-woolrich-2017-pnas.pdf, `hierarchical_organization_two_metastates`)
  - states: "giving rise to two very distinct sets of states, which are referred to as metastates." (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probabilities_not_random`)
  - states: "reveals two sets of states or metastates" (vidaurre-smith-woolrich-2017-pnas.pdf, `within_metastate_cycling_less_between`)
- **claim_1** (claim), `supported`: Separately, metastate occupancy/profile measures are subject-specific across sessions.
  - states: "the metastate FOs are consistent across sessions and can be reliably predicted." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_fos_consistent_across_sessions`)
  - weaker: "the proportion of time spent in each metastate is very subject-specific" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_occupancy_subject_specific`)
  - weaker: "we could also expect them to be very subject-specific measures." (vidaurre-smith-woolrich-2017-pnas.pdf, `time_spent_in_metastates_associated_with_behavioral_traits`)
- **claim_1** (claim), `supported`: Metastate occupancy/profile measures show familial/heritable structure.
  - states: "the proportion of time spent in each metastate is very subject-specific and significantly heritable." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_occupancy_subject_specific`)
  - states: "many of the differences were actually due to the heritability of the metastate profile" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_profile_heritability`)
- **claim_1** (claim), `supported`: Metastate occupancy/profile measures relate to broad behavioral/cognitive traits.
  - states: "the proportion of time spent in each metastate is associated with behavioral traits" (vidaurre-smith-woolrich-2017-pnas.pdf, `time_spent_in_metastates_associated_with_behavioral_traits`)
- **claim_1** (claim), `supported`: Transition probabilities also vary across subjects.
  - states: "transition probabilities (although estimated in the HMM at the group level) can vary across subjects" (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probabilities_vary_across_subjects`)
- **claim_2** (claim), `supported`: In a small source-reconstructed resting-state MEG group-HMM study of nine healthy subjects, whole-brain neural activity can be described by fast transient HMM states with HMM-inferred apparent sub-second dwell times.
  - weaker: "Due to the assumption of mutual exclusivity of the HMM states, we should be cautious in automatically interpreting the fast switching between states in the form of short life times as a property of the underlying spontaneous activity." (baker-elife-2014.pdf, `caution_interpreting_fast_switching`)
  - states: "Using a distinct methodology that is able to resolve changes in functional connectivity at high temporal resolution, we identified short-lived (100-200 ms) states that represent unique spatiotemporal patterns of neural activity." (baker-elife-2014.pdf, `short_lived_states_identified`)
  - states: "The state life times were short, between 100 ms and 200 ms on average." (baker-elife-2014.pdf, `state_life_times_100_to_200_ms`)
  - weaker: "By modeling these fluctuations using the fractional occupancy time course computed at a range of different window widths, we show that they are best described by sub-second temporal dynamics with coordinated fluctuations on the order of 200-400 ms." (baker-elife-2014.pdf, `sub_second_temporal_dynamics_200_400_ms`)
  - states: "Using a novel approach that identifies the points in time at which unique patterns of activity recur, we reveal transient (100-200 ms) brain states with spatial topographies similar to those of well-known resting state networks." (baker-elife-2014.pdf, `transient_brain_states_100_200_ms`)
- **claim_2** (claim), `supported`: In resting-state fMRI, transition probabilities depend more on functional-connectivity similarity than on activation-pattern similarity.
  - states: "the probability of transition between states heavily depends on how similar the brain networks in those states are (estimated using the correlation between the brain state functional connectivity matrices) but very little on the correlation between the brain state activation patterns" (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probability_depends_on_fc_similarity`)
- **rel_2** (relationship), `supported`: HMM transitions between large-scale brain networks are structured into metastates
  - states: "More specifically, there is a hierarchical organization of the brain networks into two major metastates" (vidaurre-smith-woolrich-2017-pnas.pdf, `hierarchical_organization_two_metastates`)
  - states: "Transitions between brain networks are not random, giving rise to two very distinct sets of states, which are referred to as metastates." (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probabilities_not_random`)
  - weaker: "the probability of transition between states heavily depends on how similar the brain networks in those states are" (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probability_depends_on_fc_similarity`)
  - states: "Community discovery analysis using the transition probability matrix as an input (22) reveals two sets of states or metastates" (vidaurre-smith-woolrich-2017-pnas.pdf, `two_metastates_revealed`)
- **rel_3** (relationship), `supported`: metastate occupancy/profile measures are subject-specific to subject identity
  - weaker: "Fig. 4D (Left) shows that identical twins, followed by nonidentical twins and then nontwin siblings, all have a closer metastate profile than unrelated individuals." (vidaurre-smith-woolrich-2017-pnas.pdf, `familial_gradient_metastate_profile_similarity`)
  - weaker: "Fig. 4C shows that, despite the fact that the subjects were scanned on different days, the metastate FOs are consistent across sessions and can be reliably predicted." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_fos_consistent_across_sessions`)
  - states: "We then demonstrate that the proportion of time spent in each metastate is very subject-specific and significantly heritable." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_occupancy_subject_specific`)
  - weaker: "Not only can we predict the metastate occupancy in a new session using the occupancy from previous sessions but we can also significantly predict the occupancy using behavioral information of the subject." (vidaurre-smith-woolrich-2017-pnas.pdf, `new_session_metastate_occupancy_predicted`)
- **rel_4** (relationship), `supported`: metastate occupancy/profile measures are associated with heritability
  - weaker: "identical twins, followed by nonidentical twins and then nontwin siblings, all have a closer metastate profile than unrelated individuals." (vidaurre-smith-woolrich-2017-pnas.pdf, `familial_gradient_metastate_profile_similarity`)
  - states: "the proportion of time spent in each metastate is very subject-specific and significantly heritable." (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_occupancy_heritable`)
  - states: "the heritability of the metastate profile" (vidaurre-smith-woolrich-2017-pnas.pdf, `metastate_profile_heritability`)
  - states: "both the states' FO and the metastates' FO are also highly heritable." (vidaurre-smith-woolrich-2017-pnas.pdf, `states_and_metastates_fo_highly_heritable`)
  - states: "the proportion of time that a subject spends in each brain network and metastate is a consistent subject-specific measure, is heritable" (vidaurre-smith-woolrich-2017-pnas.pdf, `time_in_network_and_metastate_heritable`)
- **rel_6** (relationship), `supported`: whole-brain neural activity organises into fast transient states
  - states: "Using a distinct methodology that is able to resolve changes in functional connectivity at high temporal resolution, we identified short-lived (100-200 ms) states that represent unique spatiotemporal patterns of neural activity." (baker-elife-2014.pdf, `short_lived_states_identified`)
  - weaker: "Here, we present a study that identifies transient networks of brain activity, with no prior assumptions on the brain areas or time scales involved." (baker-elife-2014.pdf, `study_identifies_transient_networks`)
  - states: "Using a novel approach that identifies the points in time at which unique patterns of activity recur, we reveal transient (100-200 ms) brain states with spatial topographies similar to those of well-known resting state networks." (baker-elife-2014.pdf, `transient_brain_states_100_200_ms`)
  - weaker: "We have shown that whole brain spontaneous activity may be broken down into a set of distinct connectivity patterns that appear to be stable for periods of 100-200 ms." (baker-elife-2014.pdf, `whole_brain_activity_distinct_connectivity_patterns`)
- **rel_7** (relationship), `supported`: fast transient states have sub-second dwell times
  - weaker: "individual resting state networks were typically stable for only 100 ms to 200 ms." (baker-elife-2014.pdf, `resting_state_networks_stable_100_to_200_ms`)
  - states: "The state life times were short, between 100 ms and 200 ms on average." (baker-elife-2014.pdf, `state_life_times_100_to_200_ms`)
  - weaker: "best described by sub-second temporal dynamics with coordinated fluctuations on the order of 200-400 ms" (baker-elife-2014.pdf, `sub_second_temporal_dynamics_200_400_ms`)
  - states: "transient (100-200 ms) brain states" (baker-elife-2014.pdf, `transient_brain_states_100_200_ms`)
- **rel_8** (relationship), `supported`: temporal transition structure appears informative beyond static activation-pattern identity
  - weaker: "the spontaneous transitions between networks of interacting brain areas are predictable" (vidaurre-smith-woolrich-2017-pnas.pdf, `predictable_spontaneous_transitions`)
  - weaker: "Transitions between brain networks are not random ... some transitions are much more likely than others." (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probabilities_not_random`)
  - states: "the probability of transition between states heavily depends on how similar the brain networks in those states are (estimated using the correlation between the brain state functional connectivity matrices) but very little on the correlation between the brain state activation patterns" (vidaurre-smith-woolrich-2017-pnas.pdf, `transition_probability_depends_on_fc_similarity`)
- **rel_9** (relationship), `supported`: HMM-derived brain states are summarized by fractional occupancy of a single state
  - states: "Fractional occupancy is defined as the fraction of time spent in each state" (baker-elife-2014.pdf, `fractional_occupancy_definition`)
  - states: "if matrix R refers to the FO for all subjects, such that R i,k is the proportion of time spent by subject i in state k" (vidaurre-smith-woolrich-2017-pnas.pdf, `fo_correlation_matrix_method`)
  - states: "Occupancy is defined as the proportion of time that each subject spends in each brain state." (vidaurre-smith-woolrich-2017-pnas.pdf, `occupancy_definition`)

### New relationships, by support

- supported: none
- partly: rel_1 (transition-graph entropy is a stronger predictor of dimensional trait variation than fractional occupancy of a single state); rel_5 (metastate occupancy/profile measures predict behavioural traits)
- unsupported: none
- unjudged: none
- openly_untested: none
