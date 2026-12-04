<template>
  <GroupElement name="assessmentGroup" :class="'mb-4'">
    <StaticElement name="assessmentGroupLoading" v-if="!dataLoaded">
      <div class="d-flex justify-content-center">
        <div class="spinner-border" role="status">
          <span class="visually-hidden">Loading selections...</span>
        </div>
      </div>
    </StaticElement>
    <StaticElement name="assessmentGroupDuplicateAssessment" v-if="duplication">
      <div class="alert alert-danger">
        Another user from your trust is already editing this assessment at the present time, so you are advised to log out and come back later.
      </div>
    </StaticElement>
    <GroupElement name="assessmentGroupLoaded" v-if="dataLoaded && !duplication">
      <StaticElement name="selectionHeading">
        <h2>Assessment Selection</h2>
      </StaticElement>
      <StaticElement name="assessmentGroupLoadedIntroPara">
        <p>
          It is now possible to test more than one type of ePrescribing System deployed 
          in your trust. Users can also do both an adult and a separate paediatric assessment 
          for an individual ePrescribing system. If both adult and paediatric prescribing are undertaken, 
          <strong>both assessments should be completed</strong>. Please work through each 
          assessment one at a time i.e., complete one assessment fully before starting the next.
        </p>
      </StaticElement>
                      
      <GroupElement name="continueAssessmentGroup" v-if="incompleteAssessments.length != 0">
        <table class="table table-striped caption-top vf-col-12">
          <caption><h3>You can continue with any of the following assessments:</h3></caption>
          <thead>
            <tr>
              <th>ePrescribing System</th>
              <th>Patient Type</th>
              <th>Assessment Status</th>
              <th>Created On</th>
              <th>By User</th>
              <th>Last Update</th>
              <th>By User</th>
              <th>&nbsp;</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="assessment in incompleteAssessments">                  
              <td>{{ assessment.ep_service.name == 'Other' ? assessment.other_ep_service : assessment.ep_service.name }}</td>
              <td>{{ assessment.patient_type }}</td>
              <td>{{ assessment.state == 'System complete' ? 'System information completed' : assessment.state }}</td>
              <td>{{ convertDate(assessment.createdAt, false) }}</td>
              <td>{{ assessment.eprase_creator_email || 'Not recorded' }}</td>
              <td>{{ convertDate(assessment.updatedAt, true) }}</td>
              <td>{{ assessment.eprase_updater_email || 'Not recorded' }}</td>
              <td>
                <ButtonElement v-if="!assessment.isLocked" :name="'select-' + assessment.documentId" title="Continue with this assessment" @click="continueAssessment(assessment.documentId)">
                  <i class="bi bi-play-fill me-2"></i>Select
                </ButtonElement>
                <ButtonElement v-if="assessment.isLocked" :name="'select-' + assessment.documentId" :disabled="true" title="This assessment is currently being edited by another user - please try again later" danger>
                  <i class="bi bi-person-lock"></i>Locked
                </ButtonElement>
              </td>
            </tr>
          </tbody>
        </table>           
      </GroupElement>

      <GroupElement name="reportAssessmentGroup" v-if="completeAssessments.length != 0">
        <table class="table table-striped caption-top vf-col-12">
          <caption><h3>You can view the final reports for the following assessments:</h3></caption>
          <thead>
            <tr>
              <th>ePrescribing System</th>
              <th>Patient Type</th>
              <th>Assessment Status</th>
              <th>Created on</th>
              <th>By User</th>
              <th>Last Update</th>
              <th>By User</th>
              <th>&nbsp;</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="assessment in completeAssessments">                  
              <td>{{ assessment.ep_service.name == 'Other' ? assessment.other_ep_service : assessment.ep_service.name }}</td>
              <td>{{ assessment.patient_type }}</td>
              <td>{{ assessment.state }}</td>
              <td>{{ convertDate(assessment.createdAt, false) }}</td>
              <td>{{ assessment.eprase_creator_email || 'Not recorded' }}</td>
              <td>{{ convertDate(assessment.updatedAt, true) }}</td>
              <td>{{ assessment.eprase_updater_email || 'Not recorded' }}</td>
              <td>
                <ButtonElement :name="'select-' + assessment.documentId" title="Continue with this assessment" @click="continueAssessment(assessment.documentId)">
                  <i class="bi bi-play-fill me-2"></i>Select
                </ButtonElement>                
              </td>
            </tr>
          </tbody>
        </table>           
      </GroupElement>

      <GroupElement name="archiveAssessmentReports" v-if="archives.length != 0">
        <table class="table table-striped caption-top vf-col-12">
          <caption><h3 style="color: #025bb6">You can view the archived PDF reports for the following assessments from previous years:</h3></caption>
          <thead>
            <tr>
              <th>ePrescribing System</th>
              <th>Patient Type</th>
              <th>ePRaSE Version</th>
              <th>Year</th> 
              <th>&nbsp;</th>         
            </tr>
          </thead>
          <tbody>
            <tr v-for="archRep in archives">
              <td>{{ archRep.ep_system }}</td>
              <td>{{ archRep.assessment_type }}</td>
              <td>{{ archRep.eprase_version }}</td>
              <td>{{ archRep.year }}</td>
              <td>
                <ButtonElement :name="'view-pdf-' + archRep.documentId" title="View this assessment report (opens in a new tab)" @click="showArchiveReport(archRep.pdf_name)">
                  <i class="bi bi-play-fill me-2"></i>View
                </ButtonElement>                
              </td>
            </tr>
          </tbody>
        </table>        
      </GroupElement>

      <GroupElement name="newAssessmentGroup">
        <StaticElement name="newAssessmentCaption">
          <h3>Start a new assessment</h3>
        </StaticElement>
        <ObjectElement name="selection" ref="selectionData"> 
          <SelectElement name="epService"
            @change="changedEpSystem"
            :label="embolden('For ePrescribing system', true)"
            :native="false" 
            :search="true"
            :track-by="['label', 'value']"
            :items="getEpSystemNames"
            :object="true"
            :messages="{required: 'Name of ePrescribing system is required'}"           
            :rules="['required', $vueform.rules.nonEmptyObject]"
          />
          <TextElement v-if="isOtherEpSystem" name="otherEpService" placeholder="Name of your ePrescribing system"
            :label="embolden('Name of ePrescribing system', true)"
            :debounce="200" 
            :messages="{required: 'Other ePrescribing system name is required'}" 
            :rules="['required', 'fieldIsOther:selection.epService', otherEpSystemValidator]" />
          <RadiogroupElement name="patientType"
            :label="embolden('For patient type', true)"      
            :items="[
              { value: 'Adult', label: 'Adults', disabled: !adultAssessmentAllowed },
              { value: 'Paediatric', label: 'Paediatrics', disabled: !paediatricAssessmentAllowed }]"
            :messages="{required: 'Select an option'}"
            :rules="['required']"
          />
          <!-- https://github.com/NewcastleRSE/Vue-eprase/issues/437 -->
          <TagsElement name="associatedInstitutions"
            :label="embolden('If completing and submitting the assessment for your own and another trust, select the other organisation(s) here:', false)"                              
            :items="allInstitutionsBarMine"
            :break-tags="true"
            :rules="['max:4']"                              
            :messages="{'max': 'You can submit for a maximum of 4 other trusts'}"
          />
          <!-- Consent questions removed - fields in db retained -->
          <HiddenElement name="shareTrustsOptOut" default="1" />
          <HiddenElement name="shareSuppliersOptOut" default="1" />
          <!-- Removed 15/06/2026 David - no longer required -->         
          <!-- <GroupElement name="sharingConsentQuestions" class="alert alert-warning mt-4" role="alert">
            <CheckboxElement name="shareTrustsOptOut">
              <span v-html="embolden('Good mitigation results from this ePRaSE assessment will be shared with <i>other NHS trusts</i> to support learning on ePrescribing system optimisation.<br>If you <i>do not</i> consent to sharing your data, please opt out by checking this box')"></span>
            </CheckboxElement>          
            <CheckboxElement name="shareSuppliersOptOut">
              <span v-html="embolden('Good mitigation results may be shared with <i>ePrescribing system suppliers</i> to support learning on ePrescribing system optimisation.<br>If you <i>do not</i> consent to sharing your data, please opt out by checking this box')"></span>
            </CheckboxElement>   
          </GroupElement>  -->
          <!-- End of removed block -->
          <!-- Added 15/06/2026 David as per https://github.com/NewcastleRSE/Vue-eprase/issues/381 -->
          <StaticElement name="dataNoticeText" class="alert alert-info">
            <h3>Data Use Notice (ePRaSE)</h3>
            <p>Your data helps improve prescribing safety across the NHS. When you complete the ePRaSE assessment, your responses are combined with others to support national reporting and system improvement.</p>
            <p>All data shared outside your organisation is anonymous. Your organisation will not be named or identified in any public reports or dashboards.</p>
            <p>You will be able to see your own results and compare them with others, but you will not be able to identify any other organisation.</p>
            <p>Your data is used by NHS England and the ePRaSE team to understand system performance, support learning, and work with suppliers to improve safety.</p>
            <p>System suppliers only receive summary information that does not identify organisations.</p>
            <p>If you have questions about data use or governance, please <a href="mailto:nuth.eprase@nhs.net" title="Email the ePRaSE team">contact the ePRaSE team</a></p>
          </StaticElement>
        </ObjectElement>              
      </GroupElement>
         
    </GroupElement>      
  </GroupElement>
</template>

<script>

import Fuse from 'fuse.js'
import { mapState } from 'pinia'
import { rootStore } from '../stores/root'
import { assessmentStore } from '../stores/assessment'
import { authenticationStore } from '../stores/authentication'
import { isoToUkDate } from '../helpers/utils'
import { assessmentListener } from '../helpers/audit'

const otherEpSystemValidator = class extends Validator {
  get msg() {
    return 'This system is in the dropdown list, or has been used already'
  }
  // Validates 'other_ep_system' value fuzzily against the entire list of dropdown values, and against any other assessments
  // done with an 'Other' system with the same/fuzzily matched value
  check(value) {
    console.debug('otherEpSystemValidator() validator entered with', value)
    
  }
}

export default {
  name: 'AssessmentSelection',  
  computed: {
    ...mapState(assessmentStore, ['allPossibleAssessments', 'duplicateAssessmentAttempt', 'assessmentData', 'loggingOut', 'dataReady', 'selectAssessment', 'archivedReports']),
    ...mapState(authenticationStore, ['email', 'orgCode', 'orgName', 'hospital']),
    ...mapState(rootStore, ['getEpSystems', 'getInstitutions']),
    selectionData() {
      return this.assessmentData.selection
    },      
    allowNew() {
      // New assessment allowed if there is < 2 assessments for the user's institution (2 patient types - adult & child)
      return this.allPossibleAssessments.length < 2
    },   
    incompleteAssessments() {
      // Continue allowed if there are non-completed assessments
      return this.allPossibleAssessments.filter(assessment => assessment.state != 'Assessment complete')
    },
    completeAssessments() {
      // Reports are allowed if there are any completed assessments
      return this.allPossibleAssessments.filter(assessment => assessment.state == 'Assessment complete')
    }, 
    dataLoaded() {
      return this.dataReady
    },
    duplication() {
      return this.duplicateAssessmentAttempt
    },
    archives() {
      return this.archivedReports
    }
  },
  data() {
    return {
      isOtherEpSystem: false,
      adultAssessmentAllowed: true,
      paediatricAssessmentAllowed: true,
      continuingExistingAssessment: false,
      otherEpSystemValidator
    }
  },
  emits: ['jumpToStep'],
  methods: {     
    async showArchiveReport(pdfName) {
      console.group('showArchiveReport()')
      console.debug('Viewing', pdfName)

      // Another little bit of security veneer, won't stop the determined...
      const instCode = this.orgCode
      if (!pdfName.startsWith(instCode)) {
        throw new Error('Report is not tied to your institution - permission denied')
      } else {
        window.open(`https://eprasedocs.blob.core.windows.net/web/assessment_reports/${pdfName}`, '_blank')
      }      

      console.groupEnd()
    },
    async continueAssessment(assessmentId) {

      console.group('continueAssessment()')
      console.debug('Chosen to continue assessment', assessmentId)
      console.assert(assessmentId != null, 'No assessment ID supplied!')

      // Select an existing assessment
      this.continuingExistingAssessment = true
      const selectResponse = await this.selectAssessment(assessmentId)
      const wasError = await this.errorResponder(selectResponse)
      if (!wasError) {
        if (this.dataLoaded) {
          console.debug('Data loaded')
          console.groupEnd()
          this.$emit('jumpToStep', assessmentId)
        } 
      }          
      console.groupEnd()      
    },
    async allInstitutionsBarMine() {
      const response = await this.getInstitutions()
      if (response.status < 400) {
        return response.data.data.map(inst => { return { value: inst.id, label: inst.name } }).filter(inst => inst.label != this.orgName)       
      } else {
        return []
      }
    },
    async getEpSystemNames() {
      let epSystems = []
      const response = await this.getEpSystems()
      if (response.status < 400) {
        // Filter out all system names that have existing assessments for both adults and paediatrics for this institution
        // Thanks to https://bobbyhadz.com/blog/javascript-count-occurrences-of-each-element-in-array
        const excludeEpSystemCodes = this.allPossibleAssessments.map(pa => pa.ep_service.documentId)
        const frequencyCounts = excludeEpSystemCodes.reduce((accumulator, value) => {
          accumulator[value] = ++accumulator[value] || 1
          return accumulator
        }, {})
        // Don't offer ePrescribing system codes which already have 2 assessments         
        const validEpSystems = response.data.data.filter(ep => ep.name == 'Other' || !Object.keys(frequencyCounts).includes(ep.documentId) || frequencyCounts[ep.documentId] < 2)       
        epSystems = validEpSystems.map(ep => { return { value: ep.documentId, label: ep.name } })
        // Make sure 'Other' appears at the end of the list for user friendliness (system names are sorted alphabetically)
        const otherIdx = epSystems.findIndex(ep => ep.label == 'Other')
        epSystems.push(epSystems.splice(otherIdx, 1)[0]) //https://stackoverflow.com/questions/24909371/move-item-in-array-to-last-position
        epSystems.unshift({value: '', label: 'Please select...', disabled: true})
      } else {
        await this.errorResponder(response)
      }
      return epSystems
    },
    changedEpSystem(newValue, oldValue) {
      this.isOtherEpSystem = newValue.label == 'Other'
      if (!this.isOtherEpSystem) {
        // If 'Other' is selected we need to validate on submission of the form - any number of other distinct systems are allowed, but not:
        // (a) values of 'other_ep_system' which match values in the list OR
        // (b) values of 'other_ep_system' matching a previous 'Other' assessment of the same patient type
        // This is going to need some fuzzy matching and will not be foolproof - it might be a better option to have a 'My system is not in the list' button which will 
        // contact support for the system name to be added within 48 hours?  That is, remove 'Other' as an option altogether - David 04/12/2026
        //TODO add a validation rule in this file (cf scenarioCompletionValidator in AssessmentScenario.vue) which applies fuzzy match to 'other_ep_system'
        this.paediatricAssessmentAllowed = this.allPossibleAssessments.filter(pa => pa.patient_type == 'Paediatric' && pa.ep_service.documentId == newValue.value).length == 0
        this.adultAssessmentAllowed = this.allPossibleAssessments.filter(pa => pa.patient_type == 'Adult' && pa.ep_service.documentId == newValue.value).length == 0
      }             
    },
    convertDate(d, useTime) {
      return isoToUkDate(d, useTime)
    }
  },
  mounted() {
    assessmentStore().$onAction(assessmentListener)
  },
  async beforeUnmount() {
    console.group('AssessmentSelection beforeUnmount()')
    if (!this.loggingOut && !this.continuingExistingAssessment) {
      // Create a new assessment (continuation / reporting will be handled by 'continueAssessment()' above)
      console.assert(this.dataLoaded, 'AssessmentSelection beforeUnmount() hook - dataReady flag is false')
      const selectResponse = await this.selectAssessment()
      if (!this.duplicateAssessmentAttempt) {
        await this.errorResponder(selectResponse)
      } 
    }    
    console.groupEnd()
  }
}
</script>

<style scoped></style>