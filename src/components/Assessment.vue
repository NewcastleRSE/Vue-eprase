<template>
  <main class="leftalign">

    <div class="pills-banner"><img src="../assets/images/EPrase banner-01.jpg" alt="ePRaSE banner"></div>

    <div class="content p-4">

      <LoginInfo />

      <h1 class="assessment-head p-4">ePRaSE Assessment {{ year }}</h1>

      <Vueform ref="assessmentStepsForm" validate-on="change|step" v-model="allFormData" sync>
        <template #empty>
          <FormSteps ref="assessmentSteps" @next="nextStep" @previous="previousStep" @select="selectStep">
            <FormStep name="epraseIntroStep" label="Introduction to ePRaSE" :elements="['epraseIntroEl']"
              :buttons="{ previous: false }" :labels="{ next: 'Continue to Assessment Selection' }" />
            <FormStep name="selectAssessmentStep" label="Start Or Continue<br>Assessment"
              :elements="['selectAssessmentEl']" :buttons="{ previous: false }"
              :labels="{ next: 'Continue to System Information' }" />
            <FormStep name="systemInfoStep" label="ePrescribing System<br>Information" :elements="['systemInfoEl']"
              :buttons="{ previous: this.duplicateAssessmentAttempt, next: !this.duplicateAssessmentAttempt }" :labels="{
                next: 'Continue to Patient Build'
              }" />
            <FormStep name="patientBuildStep" label="Patient Build" :elements="['patientBuildEl']" :labels="{
              next: 'Continue to Scenarios',
              previous: 'Back to ePrescribing System Information'
            }" />
            <FormStep name="scenarioStep" label="Scenarios" :elements="['scenarioEl']" :labels="{
              next: 'Continue to Reports',
              previous: 'Back to Patient Build'
            }" />           
            <FormStep name="finalReportStep" label="Final Report" :elements="['finalReportEl']"
              :buttons="{ previous: false }" :labels="{
                next: 'Assessment complete'
              }" />
            <FormStep name="toolExitStep" label="Exit" :elements="['toolExitEl']"
              :buttons="{ previous: false, next: false, finish: false }" />
          </FormSteps>
          <FormElements>
            <AssessmentIntro name="epraseIntroEl" v-if="activeStep == 0" />
            <AssessmentSelection name="selectAssessmentEl" v-if="activeStep == 1" @jump-to-step="goToStep" />
            <AssessmentSystem name="systemInfoEl" v-if="activeStep == 2" />
            <AssessmentPatientBuild name="patientBuildEl" v-if="activeStep == 3" />
            <AssessmentScenario name="scenarioEl" v-if="activeStep == 4" />
            <AssessmentFinalReport name="finalReportEl" v-if="activeStep == 5" />
            <AssessmentToolExit name="toolExitEl" v-if="activeStep == 6" @jump-to-step="goToStep" />
          </FormElements>
          <FormStepsControls ref="assessmentStepsControl" />
        </template>
      </Vueform>

      <div class="px-4 my-4">
        <AppFooter />
      </div>
    </div>
    <AppLogo cls="bottomright" />
    <ErrorAlertModal ref="errorAlertModal" />
    <PracticeModal ref="practiceModal" />
  </main>
</template>

<script>

import Cookies from 'js-cookie'
import { mapState } from 'pinia'
import { appSettingsStore } from '../stores/appSettings'
import { assessmentStore } from '../stores/assessment'
import AssessmentIntro from './AssessmentIntro'
import AssessmentSelection from './AssessmentSelection'
import AssessmentSystem from './AssessmentSystem'
import AssessmentPatientBuild from './AssessmentPatientBuild'
import AssessmentScenario from './AssessmentScenario'
import AssessmentFinalReport from './AssessmentFinalReport'
import AssessmentToolExit from './AssessmentToolExit'
import LoginInfo from './LoginInfo'
import AppFooter from './AppFooter'
import AppLogo from './AppLogo'
import PracticeModal from './modals/PracticeModal'
import ErrorAlertModal from './modals/ErrorAlertModal'
import { authenticationStore } from '../stores/authentication'
import { rootStore } from '../stores/root'
import sessionTimeout from '@travishorn/session-timeout'
import { authenticationListener, rootListener } from '../helpers/audit'

export default {
  name: 'Assessment',
  computed: {
    ...mapState(rootStore, ['systemError']),
    ...mapState(authenticationStore, ['user', 'isReporter', 'isLoggedIn', 'setSessionTimer']),
    ...mapState(appSettingsStore, ['version', 'year', 'sessionInactivityTimeout', 'sessionInactivityWarningAt']),
    ...mapState(assessmentStore, ['assessmentData', 'duplicateAssessmentAttempt', 'assessmentStateIndex', 'setLoggingOut']),
    assessmentId() {
      return this.assessmentData.selection.assessmentId
    },
    assessmentState() {
      return this.assessmentData.assessmentState
    },
    allFormData: {
      get() {
        return this.assessmentData
      },
      set(newdata) {
      }
    },
    errorAlertModal() {
      return this.$refs.errorAlertModal
    },
    practiceModal() {
      return this.$refs.practiceModal
    },
    formSteps() {
      return this.$refs.assessmentSteps
    },
    formStepsControl() {
      return this.$refs.assessmentStepsControl
    }    
  },  
  components: {
    AssessmentIntro,
    AssessmentSelection,
    AssessmentSystem,
    AssessmentPatientBuild,
    AssessmentScenario,
    AssessmentFinalReport,
    AssessmentToolExit,
    LoginInfo,
    AppFooter,
    AppLogo,
    PracticeModal,
    ErrorAlertModal
  },
  data() {
    return {
      assessmentComplete: false,
      allAssessments: [],
      activeStep: 0,
      nextClicked: false,
      previousClicked: false,
      fetchedSessions: false,
      allMySessions: [],
      sessionTimeout: null,
      timeoutDialogObserver: null
    }
  },
  methods: {
    goToStep(assessmentId) {
      console.group('goToStep()')
      console.log('Assessment ID', assessmentId, 'currently stored', this.assessmentId)
      if (this.activeStep == 1) {
        // Jump to where the user left off if continuing an assessment
        console.debug('Continuing an assessment, jump to where user left off...')
        console.debug('Assessment state is', this.assessmentState)
        let toStep = null
        let enableAll = true
        switch (this.assessmentState) {
          case 'System complete':
            toStep = 'patientBuildStep'
            break
          case 'Patient build complete':
            toStep = 'scenarioStep'
            break
          case 'Scenarios complete':
            toStep = 'finalReportStep'
            break          
          case 'Assessment complete':
            toStep = 'finalReportStep'
            break
          default:
            console.assert(this.assessmentState == 'Not started')
            enableAll = false
            toStep = this.assessmentId == null ? 'epraseIntroStep' : 'systemInfoStep'
            break
        }
        this.formSteps.goTo(toStep, enableAll)
      } else if (this.activeStep == 6) {
        // Tool exit step allows user to start a new assessment
        this.formSteps.reset()
        this.formSteps.goTo('epraseIntroStep', false)
      }
      console.groupEnd()
    },    
    nextStep(toStep) {
      console.group('nextStep()')
      console.debug('Next step', toStep.index, 'steps by key', this.formSteps.steps$, 'steps by array', this.formSteps.steps$Array)
      this.nextClicked = true
      console.debug('Form data', this.allFormData)
      console.groupEnd()
    },
    previousStep(toStep) {
      console.group('previousStep()')
      console.debug('Previous step', toStep.index)
      this.previousClicked = true
      console.groupEnd()
    },
    selectStep(active, previous) {
      console.group('selectStep()')
      console.debug('Active step', active.index, 'previous', previous.index)
      console.debug('Active', active)
      console.debug('Previous', previous)
      this.activeStep = active.index
      this.nextClicked = false
      this.previousClicked = false

      // Apply primary class to all 'previous' buttons which VueForm renders as grey (secondary) - https://github.com/NewcastleRSE/Vue-eprase/issues/505
      this.$nextTick(() => {
        const controlsDiv = document.querySelector('div.vf-steps-controls')
        if (controlsDiv) {
          const prevBtn = controlsDiv.querySelector('button.vf-btn-secondary')
          if (prevBtn) {
            prevBtn.classList.remove('vf-btn-secondary')
            prevBtn.classList.add('vf-btn-primary')
          }
        } 
      })       
      console.groupEnd()
    }
  },
  async mounted() {

    console.group('Assessment top-level mounted() hook')

    // Enable auditing of errors
    rootStore().$onAction(rootListener)

    // Set up observer to detect addition of session timeout dialog so Bootstrap classes can be added
    // This avoids making copies of BS styles to manually style 3rd party elements

    this.timeoutDialogObserver = new MutationObserver((mutationList, observer) => {
      for (const mutation of mutationList) {
        if (mutation.type === "childList" && mutation.addedNodes.length > 0 && mutation.addedNodes[0].className == 'session-timeout-dialog') {
          // Create Bootstrap toast element from overall dialog
          const stDialog = mutation.addedNodes[0]
          stDialog.classList.add('toast')
          stDialog.setAttribute('role', 'alert')
          stDialog.classList.add('show')
          // Get message and create new container   
          const msg = stDialog.querySelector('p')
          const msgHead = document.createElement('h5')
          msgHead.textContent = msg.innerText
          stDialog.removeChild(msg)
          // Get button container
          const btns = stDialog.querySelector('div.buttons')
          btns.classList.add(...['mt-2', 'pt-2', 'border-top'])
          btns.querySelector('button[data-action="continue"]').className = 'btn btn-primary me-2'
          btns.querySelector('button[data-action="logout"]').className = 'btn btn-danger ms-2'
          btns.querySelector('button[data-action="logout"]').style.color = 'white'  // Not sure why adding the class dynamically doesn't add this...
          // Create new toast-body element in the hierarchy
          const tb = document.createElement('div')
          tb.className = 'toast-body'
          // Relink
          tb.appendChild(msgHead)
          tb.appendChild(btns)
          stDialog.appendChild(tb)
        }
      }
    })
    this.timeoutDialogObserver.observe(document.body, { childList: true })

    const timeoutInMins = (this.sessionInactivityTimeout - this.sessionInactivityWarningAt) / 60000

    this.sessionTimeout = sessionTimeout({
      continueText: "Continue Session",
      logoutText: 'Log Out',
      message: `Your session will expire in ${timeoutInMins} minute${timeoutInMins > 1 ? 's' : ''}`,
      onContinue: async () => {
        // Keep-alive request
        await this.isLoggedIn()
      },
      onLogout: async () => {
        // Ensure user's work is properly saved
        this.setLoggingOut(true)
        this.$router.push('/logout')
      },
      onTimeout: async () => {
        // Called when session times out (defaults to redirecting to /timed-out)
        this.setLoggingOut(true)
        this.$router.push('/logout?action=timeout')
      },
      timeoutAt: this.sessionInactivityTimeout,
      warnAt: this.sessionInactivityWarningAt,
    })
    this.setSessionTimer(this.sessionTimeout)

    authenticationStore().$onAction(authenticationListener)

    await this.$nextTick(() => {
      // Show practice modal if required
      const hidePracticeModal = Cookies.get(`hidePracticeModal-${this.user}`)
      console.debug('Hide practice modal', hidePracticeModal)
      if (hidePracticeModal != 'yes') {
        console.debug('Showing practice modal')
        this.practiceModal.show()
      }      
    }) 

    console.groupEnd()
  },
  unmounted() {
    this.timeoutDialogObserver?.disconnect()
  },
  errorCaptured(...args) {

    // console.group('errorCaptured()')
    // console.debug(args)

    // // Eliminate the 'Blocked aria-hidden on an element because its descendant retained focus' error which confuses assistive technologies when a modal is displayed...
    // const activeElement = document.activeElement
    // if (activeElement) {
    //   activeElement.blur()
    // }
    // this.errorAlertModal.show(args[0].message)
    // this.systemError(args[0].message)
    
    // this.sessionTimeout.destroy()

    // console.groupEnd()
    // return false
  }
}
</script>

<style scoped>
.assessment-head {
  text-align: center;
}
</style>
